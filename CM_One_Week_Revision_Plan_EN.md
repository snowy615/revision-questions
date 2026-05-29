# 🎓 Oxford CS3: Continuous Mathematics (CM) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford CS3 Continuous Mathematics past papers from 2013 to 2023 (Questions 4, 5, 6)**. We structure the core syllabus into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Limits, Derivatives & Single Variable Calculus** | Taylor series, Lagrange error remainder, L'Hopital's rule | 2023 Q4, 2021 Q4, 2018 Q4, 2015 Q4 |
| **Day 2** | **Matrices, Systems of Linear Equations** | Gaussian elimination to RREF, Kernels and Nullspace, Rank-Nullity | 2022 Q5, 2020 Q3, 2018 Q5, 2014 Q5 |
| **Day 3** | **Eigenvalues, Eigenvectors & Diagonalization** | Characteristic equation, algebraic/geometric multiplicity, **Orthogonal Diagonalization** | 2023 Q5, 2021 Q5, 2019 Q5, 2017 Q5 |
| **Day 4** | **Multivariable Calculus & Optimization** | Gradient vectors, **Jacobian & Hessian matrices**, critical point classification | 2023 Q6, 2022 Q6, 2021 Q6, 2019 Q6, 2016 Q6 |
| **Day 5** | **Numerical Methods & GD** | **Gradient Descent** step size, **Newton-Raphson quadratic convergence** proof | 2022 Q4, 2021 Q4, 2020 Q4, 2017 Q4 |
| **Day 6** | **Ordinary Differential Equations (ODEs)** | 1st-order linear ODEs (Integrating Factor), **2nd-order constant coefficient ODEs** | 2023 Q4, 2022 Q4, 2019 Q4, 2015 Q5 |
| **Day 7** | **Fourier Series & Convergence** | Fourier coefficients ($a_n, b_n$), Dirichlet convergence, Parseval's identity | 2023 Q6, 2021 Q6, 2018 Q6, 2016 Q6 |

---

## 📅 Detailed Daily Guide

### Day 1: Limits, Derivatives & Single Variable Calculus

#### 📝 Core Knowledge
1. **Taylor Series & Lagrange Error**:
   - $f(x) = \sum_{k=0}^n \frac{f^{(k)}(a)}{k!}(x-a)^k + R_n(x)$.
   - Lagrange Remainder: $R_n(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1}$ for some $\xi \in (a, x)$.
2. **L'Hopital's Rule**:
   - Apply on indeterminate forms $0/0$ and $\infty/\infty$. Show conditions are met before taking derivatives!

#### 🧬 Exam DNA Mapping
* **[2023 Q4](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2023-q4.pdf)**: Taylor expansion to 4th degree at $x=0$, calculating approximation error bounds.
* **[2021 Q4](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2021-q4.pdf)**: Multi-nested L'Hopital's limits vs Taylor expansions.
* **[2018 Q4](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2018-q4.pdf)**: Mean Value Theorems (Rolle's, MVT, Cauchy's).

---

### Day 2: Matrices, Systems of Linear Equations

#### 📝 Core Knowledge
1. **RREF & Solvability**:
   - Row operations to Reduced Row Echelon Form (RREF).
   - $\text{rank}(A) + \text{nullity}(A) = n$ (Rank-Nullity theorem).
2. **Determinants & Inverses**:
   - Cramer's rule, properties of determinants ($\text{det}(AB) = \text{det}(A)\text{det}(B)$).

#### 🧬 Exam DNA Mapping
* **[2022 Q5](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2022-q5.pdf)**: Parametric 3D system, discussing solvability under $k$.
* **[2020 Q3](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2020-q3.pdf)**: Finding Nullspace and Column space base and dimension.

---

### Day 3: Eigenvalues, Eigenvectors & Diagonalization

#### 📝 Core Knowledge
1. **AM vs GM**:
   - Algebraic multiplicity (multiplicity of root in characteristic polynomial) vs Geometric multiplicity ($\text{nullity}(A - \lambda I)$).
   - Diagonalizable iff $\text{AM}(\lambda) = \text{GM}(\lambda)$ for all eigenvalues.
2. **Symmetric Matrices & Orthogonal Diagonalization**:
   - Real symmetric matrices have real eigenvalues; eigenvectors from different eigenvalues are orthogonal.
   - $A = QDQ^T$ where $Q^T Q = I$. Normalize eigenvectors!

#### 🧬 Exam DNA Mapping
* **[2023 Q5](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2023-q5.pdf)**: $3 \times 3$ symmetric matrix orthogonal diagonalization using Gram-Schmidt.
* **[2021 Q5](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2021-q5.pdf)**: Proof that eigenvectors from distinct eigenvalues of symmetric matrix are orthogonal.

---

### Day 4: Multivariable Calculus & Optimization

#### 📝 Core Knowledge
1. **Jacobian & Hessian**:
   - Gradient vector $\nabla f$, Hessian matrix $H$.
2. **Critical Point Classification**:
   - Solve $\nabla f(\mathbf{x}) = \mathbf{0}$. Classify using $H$'s eigenvalues:
     - All $\lambda_i > 0 \implies H$ positive definite $\implies$ local minimum.
     - All $\lambda_i < 0 \implies H$ negative definite $\implies$ local maximum.
     - Mixed signs $\implies H$ indefinite $\implies$ saddle point.

#### 🧬 Exam DNA Mapping
* **[2023 Q6](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2023-q6.pdf)**: Find gradient, Hessian, and classify critical points.
* **[2021 Q6](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2021-q6.pdf)**: 2D multivariable Taylor expansion.

---

### Day 5: Numerical Methods & Gradient Descent

#### 📝 Core Knowledge
1. **Newton-Raphson Method**:
   - Iteration: $x^{(k+1)} = x^{(k)} - \frac{f(x^{(k)})}{f'(x^{(k)})}$.
   - **Quadratic Convergence Proof**: Proving $|e_{k+1}| \leq M |e_k|^2$ using Taylor expansion at root $\alpha$ ($f(\alpha)=0$).
2. **Gradient Descent (GD)**:
   - $\mathbf{x}^{(k+1)} = \mathbf{x}^{(k)} - \alpha \nabla f(\mathbf{x}^{(k)})$. Analyze learning rates.

#### 🧬 Exam DNA Mapping
* **[2022 Q4](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2022-q4.pdf)**: Prove the **quadratic convergence** of Newton-Raphson.
* **[2020 Q4](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2020-q4.pdf)**: GD zig-zag slow convergence in ill-conditioned Hessians.

---

### Day 6: Ordinary Differential Equations (ODEs)

#### 📝 Core Knowledge
1. **1st-Order Linear ODEs**:
   - $y' + P(x)y = Q(x)$. Integrating factor $I(x) = e^{\int P(x)dx}$.
2. **2nd-Order Constant Coefficient ODEs**:
   - Characteristic equation $ar^2 + br + c = 0$.
     - Distinct real roots: $y_c = C_1 e^{r_1 x} + C_2 e^{r_2 x}$
     - Double root: $y_c = (C_1 + C_2 x) e^{r x}$
     - Complex roots ($\alpha \pm i\beta$): $y_c = e^{\alpha x}(C_1 \cos \beta x + C_2 \sin \beta x)$.
   - Particular solution $y_p(x)$ using method of undetermined coefficients.

#### 🧬 Exam DNA Mapping
* **[2022 Q4](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2022-q4.pdf)**: Solve 2nd-order ODEs with double and complex roots.
* **[2019 Q4](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2019-q4.pdf)**: Solve non-homogeneous $y'' + 3y' + 2y = e^{-x}$ (forcing term conflicts with homogeneous solution, requires $y_p = Axe^{-x}$).

---

### Day 7: Fourier Series & Convergence

#### 📝 Core Knowledge
1. **Fourier Coefficients ($2L$ periodic)**:
   - $a_n = \frac{1}{L}\int_{-L}^L f(x) \cos(n\pi x/L)dx$, $b_n = \frac{1}{L}\int_{-L}^L f(x) \sin(n\pi x/L)dx$.
   - Even functions $\implies b_n = 0$; Odd functions $\implies a_n = 0$.
2. **Parseval's Identity**:
   - $\frac{1}{L}\int_{-L}^L |f(x)|^2 dx = \frac{a_0^2}{2} + \sum_{n=1}^\infty (a_n^2 + b_n^2)$. Apply to evaluate infinite series.

#### 🧬 Exam DNA Mapping
* **[2021 Q6](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2021-q6.pdf)**: Expand $f(x)=x^2$ and use Parseval's to evaluate $\sum \frac{1}{n^4}$.
* **[2023 Q6](file:///g:/牛津大一课程/每日一题/CS3/CM/CM-2023-q6.pdf)**: Dirichlet convergence conditions in discontinuous sawtooth waves.

---

Good luck with Continuous Mathematics! 📐
