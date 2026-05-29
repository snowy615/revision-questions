# 🎓 Oxford CS3: Probability (PQ) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford CS3 Probability past papers from 2013 to 2023 (Questions 7, 8, 9)**. We structure the core syllabus into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Probability Spaces & Conditional Probability** | 3 probability axioms, Law of Total Probability, **Bayes' Theorem** | 2023 Q7, 2021 Q7, 2019 Q7, 2015 Q7 |
| **Day 2** | **Discrete Random Variables & Memorylessness** | PMF/CDF, standard distributions (Binomial, Geometric, Poisson), Memorylessness | 2022 Q8, 2021 Q8, 2018 Q7, 2014 Q8 |
| **Day 3** | **Continuous Random Variables & Transforms** | PDF/CDF, Uniform, Exponential, Gaussian distributions, Jacobians, variable transforms | 2023 Q8, 2022 Q7, 2019 Q8, 2016 Q8 |
| **Day 4** | **Expectation, Variance & Total Expectation** | Linearity of expectation, covariance/correlation, **Law of Total Expectation** | 2023 Q9, 2022 Q9, 2021 Q9, 2018 Q8 |
| **Day 5** | **Joint Distributions, Inequalities & Limit Theorems** | Marginals, **Markov and Chebyshev inequalities**, Weak Law of Large Numbers (WLLN) | 2022 Q9, 2020 Q5, 2019 Q9, 2015 Q9 |
| **Day 6** | **Probability Generating Functions (PGFs)** | **PGF** properties and moments, sum of independent variables, **Branching extinction** | 2023 Q8, 2021 Q8, 2018 Q9, 2017 Q8 |
| **Day 7** | **Markov Chains & Random Walks** | Chapman-Kolmogorov, state classification, **Stationary distribution**, Gambler's Ruin | 2023 Q9, 2021 Q9, 2019 Q9, 2016 Q9 |

---

## 📅 Detailed Daily Guide

### Day 1: Probability Spaces & Conditional Probability

#### 📝 Core Knowledge
1. **Probability Spaces**:
   - Axiomatic triplet $(\Omega, \mathcal{F}, P)$.
2. **Law of Total Probability (LTP)**:
   - If $B_1, \dots, B_n$ is a partition of $\Omega$, then $P(A) = \sum_{i=1}^n P(A \mid B_i)P(B_i)$.
3. **Bayes' Theorem**:
   - $P(B_k \mid A) = \frac{P(A \mid B_k)P(B_k)}{\sum P(A \mid B_i)P(B_i)}$. Used to transition from prior to posterior probabilities.

#### 🧬 Exam DNA Mapping
* **[2023 Q7](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2023-q7.pdf)**: False positive/negative medical screening. Calculate post-screening confirmation probabilities.
* **[2019 Q7](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2019-q7.pdf)**: Coin tossing game. Set up recurrence relations for conditional probabilities.

---

### Day 2: Discrete Random Variables & Memorylessness

#### 📝 Core Knowledge
1. **Classical Distributions**:
   - Bernoulli, Binomial, Geometric, Poisson.
   - **Poisson Approximation**: Limit of Binomial as $n \to \infty, p \to 0, np = \lambda$.
2. **Geometric Memorylessness**:
   - Theorem: $P(X > s+t \mid X > s) = P(X > t)$ for $s, t \in \mathbb{Z}^+$. Past failures do not affect future success rates.

#### 🧬 Exam DNA Mapping
* **[2022 Q8](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2022-q8.pdf)**: Prove the Binomial convergence to Poisson.
* **[2018 Q7](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2018-q7.pdf)**: Prove that the sum of independent Poisson variables is also Poisson.

---

### Day 3: Continuous Random Variables & Transforms

#### 📝 Core Knowledge
1. **PDF / CDF**:
   - $F_X(x) = \int_{-\infty}^x f_X(t)dt \implies f_X(x) = F_X'(x)$.
2. **Exponential Distribution**:
   - PDF $f(x) = \lambda e^{-\lambda x}$. The only continuous memoryless distribution.
3. **1D Transformation**:
   - $f_Y(y) = f_X(g^{-1}(y)) \left| \frac{dg^{-1}(y)}{dy} \right|$ for monotonic $g$.
4. **2D Transformation**:
   - Requires calculating the **Jacobian determinant** to correct space scaling.

#### 🧬 Exam DNA Mapping
* **[2023 Q8](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2023-q8.pdf)**: Inverse transform sampling: show $Y = -\frac{1}{\lambda}\ln(X)$ is Exponentially distributed when $X \sim \text{Uniform}(0,1)$.
* **[2019 Q8](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2019-q8.pdf)**: Box-Muller transformation. Map two independent Uniform variables to two standard Gaussian variables using Jacobians.

---

### Day 4: Expectation, Variance & Total Expectation

#### 📝 Core Knowledge
1. **Linearity of Expectation**:
   - $E[aX + bY] = aE[X] + bE[Y]$ holds **regardless of independence**!
2. **Variance & Covariance**:
   - $\text{Var}(X) = E[X^2] - (E[X])^2$.
   - $\text{Var}(X+Y) = \text{Var}(X) + \text{Var}(Y) + 2\text{Cov}(X, Y)$ where $\text{Cov}(X,Y) = E[XY]-E[X]E[Y]$.
3. **Tower Rule (Law of Total Expectation)**:
   - $E[X] = E[E[X \mid Y]]$. Solves random-length composite processes.

#### 🧬 Exam DNA Mapping
* **[2022 Q9](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2022-q9.pdf)**: Calculate expected sum and variance for $n$ non-independent variables.
* **[2021 Q9](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2021-q9.pdf)**: Prove Tower Rule and calculate random walk average cover steps.

---

### Day 5: Joint Distributions, Inequalities & Limit Theorems

#### 📝 Core Knowledge
1. **Markov's Inequality**:
   - $P(X \geq a) \leq \frac{E[X]}{a}$ for non-negative $X$ and $a > 0$.
2. **Chebyshev's Inequality**:
   - $P(|X - E[X]| \geq k) \leq \frac{\text{Var}(X)}{k^2}$ for $k > 0$.
3. **Weak Law of Large Numbers (WLLN)**:
   - Sample mean converges in probability to the expectation. Prove using Chebyshev's.

#### 🧬 Exam DNA Mapping
* **[2022 Q9](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2022-q9.pdf)**: Use Markov's and Chebyshev's to estimate routing collision probabilities and evaluate tightness.
* **[2015 Q9](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2015-q9.pdf)**: Prove Chebyshev's and use it to prove the WLLN.

---

### Day 6: Probability Generating Functions & Branching Processes

#### 📝 Core Knowledge
1. **Probability Generating Function (PGF)**:
   - $G_X(s) = E[s^X] = \sum P(X=k)s^k$.
   - Moments: $E[X] = G_X'(1)$, $\text{Var}(X) = G_X''(1) + G_X'(1) - (G_X'(1))^2$.
2. **Branching Process**:
   - $Z_n = \sum_{i=1}^{Z_{n-1}} X_i$. $G_{Z_n}(s) = G_{Z_{n-1}}(G_X(s))$.
   - **Extinction Probability ($\eta$)**: The **smallest non-negative root** of the equation **$G_X(s) = s$** on $[0,1]$.

#### 🧬 Exam DNA Mapping
* **[2023 Q8](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2023-q8.pdf)**: Solve $G(s)=s$ to find the exact extinction probability for a fission branching process.
* **[2018 Q9](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2018-q9.pdf)**: Prove $G_{X+Y}(s)=G_X(s)G_Y(s)$ for independent variables, and derive the $G_{Z_n}(s)$ composition formula.

---

### Day 7: Markov Chains & Random Walks

#### 📝 Core Knowledge
1. **Chapman-Kolmogorov Equations**:
   - $P^{m+n} = P^m P^n$.
2. **Stationary Distribution ($\boldsymbol{\pi}$)**:
   - Solve: **$\boldsymbol{\pi} P = \boldsymbol{\pi}$ and $\sum \pi_i = 1$**.
3. **Absorbing States**:
   - Set up linear equations for absorption probabilities $h_i = \sum p_{ij}h_j$ with boundary conditions.

#### 🧬 Exam DNA Mapping
* **[2023 Q9](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2023-q9.pdf)**: Find the unique stationary distribution for an irreducible, aperiodic 3-state chain.
* **[2021 Q9](file:///g:/牛津大一课程/每日一题/CS3/PQ/PQ-2021-q9.pdf)**: Gambler's Ruin. Set up boundary barriers and solve absorption equations.

---

Good luck with Probability! 🎲
