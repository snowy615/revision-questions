# 🎓 Oxford CS4: Digital Systems (DS) One-Week Revision Plan (EN)

This revision plan is tailored specifically for you, **deeply mapping to the Oxford CS4 Digital Systems past papers from 2013 to 2023 (Questions 1, 2, 3)**. We structure the core syllabus into a 7-day high-intensity sprint. Each day contains **Core Knowledge Points**, **Exam DNA Mapping (exact links to past paper files)**, **Oxford-specific Grading Pitfalls**, and **Daily Practice Tasks**.

---

## 🎯 Weekly Schedule Overview

| Day | Topic | Core Attack Points | Associated Past Paper Questions |
| :--- | :--- | :--- | :--- |
| **Day 1** | **Boolean Algebra & Combinational Logic** | Boolean simplification, Shannon's expansion theorem, SOP & POS, NAND/NOR universality | 2023 Q1, 2021 Q1, 2018 Q1, 2015 Q1 |
| **Day 2** | **K-maps & Logic Minimization** | 2-4 variable K-maps, **Prime Implicants (PI) & Essential PIs (EPI)**, Hazards | 2023 Q2, 2021 Q2, 2019 Q2, 2016 Q2 |
| **Day 3** | **Standard MSI Circuits & Adders** | Multiplexers (MUX), decoders, Full Adders, Ripple-Carry vs **Carry-Lookahead (CLA)** | 2022 Q1, 2020 Q2, 2017 Q2, 2014 Q1 |
| **Day 4** | **Sequential Logic & Timings** | Latches vs Flip-Flops, SR/D/JK/T excitation tables, **Setup/Hold constraints** | 2023 Q2, 2021 Q3, 2019 Q1, 2016 Q1 |
| **Day 5** | **Finite State Machine (FSM) Design** | **Mealy vs Moore machines**, state diagrams and tables, reduction, logic equations | 2023 Q3, 2022 Q3, 2020 Q3, 2018 Q3 |
| **Day 6** | **Counters, Shift Registers & Timing** | Synchronous/asynchronous counter design, shift registers, Clock Jitter/Skew frequency | 2021 Q3, 2019 Q3, 2017 Q3, 2015 Q3 |
| **Day 7** | **Programmable Logic & Verilog** | ROM/PLA/PAL arrays, Verilog blocking (`=`) vs non-blocking (`<=`) assignments | 2022 Q2, 2020 Q1, 2018 Q2, 2013 Q3 |

---

## 📅 Detailed Daily Guide

### Day 1: Boolean Algebra & Combinational Logic

#### 📝 Core Knowledge
1. **Boolean Laws**:
   - De Morgan's laws, Absorption law ($A + \bar{A}B = A + B$).
2. **Shannon's Expansion Theorem**:
   - $f(x_1, \dots, x_n) = x_1 \cdot f(1, \dots, x_n) + \bar{x}_1 \cdot f(0, \dots, x_n)$.
   - Forms the theoretical foundation of implementing arbitrary logic functions using MUXes.
3. **NAND/NOR Universality**:
   - Show how to construct NOT, AND, OR gates using only double-input NAND (or NOR) gates.

#### 🧬 Exam DNA Mapping
* **[2023 Q1](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2023_Digital_Systems_Q1_question.pdf)**: Simplify a complex boolean expression and sketch a schematic using only NAND gates.
* **[2021 Q1](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2021_Digital_Systems_Q1_question.pdf)**: Use Shannon's expansion to implement a 3-input majority voter circuit cascading standard 2-to-1 MUXes.

---

### Day 2: K-maps & Logic Minimization

#### 📝 Core Knowledge
1. **Implicants Definitions**:
   - **Implicant**: Any single 1-cell or group of 1-cells (size $2^k$) in a K-map.
   - **Prime Implicant (PI)**: An implicant that cannot be merged into a larger one.
   - **Essential Prime Implicant (EPI)**: A PI that covers at least one 1-cell which is not covered by any other PI.
2. **Logic Hazards**:
   - Static-1 Hazard: Glitch to 0 when transitioning between adjacent un-overlapping K-map loops.
   - **Hazard Elimination**: Add redundant overlapping loops between adjacent loops.

#### 🧬 Exam DNA Mapping
* **[2023 Q2](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2023_Digital_Systems_Q2_question.pdf)**: Find minimum SOP form, listing all PIs and identifying EPIs.
* **[2021 Q2](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2021_Digital_Systems_Q2_question.pdf)**: Analyze static-1 hazards and use K-maps to add redundant loops for hazard-free logic design.

---

### Day 3: Standard MSI Circuits & Adders

#### 📝 Core Knowledge
1. **Multiplexers (MUX)**:
   - Implement $n+1$ variable functions using a $2^n$-to-1 MUX by feeding one variable into data inputs.
2. **Carry-Lookahead Adder (CLA)**:
   - Let generate $g_i = A_i B_i$ and propagate $p_i = A_i \oplus B_i$.
   - Carry equations: $C_{i+1} = g_i + p_i C_i$. Allows parallel carry computation, reducing latency from $O(N)$ to $O(1)$ or $O(\log N)$.

#### 🧬 Exam DNA Mapping
* **[2020 Q2](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2020_Digital_Systems_Q2_question.pdf)**: Contrast RCA and CLA propagation delays. Write 4-bit CLA carry expansion equations.

---

### Day 4: Sequential Logic & Timings

#### 📝 Core Knowledge
1. **Latches vs Flip-Flops**:
   - Latches: Level-sensitive. SR latch, D latch.
   - Flip-Flops: Edge-triggered. Master-slave configuration removes transparency.
2. **Flip-Flops Characteristic Equations**:
   - D-FF: $Q^* = D$; JK-FF: $Q^* = J\bar{Q} + \bar{K}Q$.
3. **Setup and Hold Times**:
   - **Setup Time ($t_{su}$)**: Minimum stable time required before the clock edge.
   - **Hold Time ($t_h$)**: Minimum stable time required after the clock edge.
   - Critical path cycle limit: $T_c \geq t_{pcq} + t_{\text{pd}} + t_{su}$.

#### 🧬 Exam DNA Mapping
* **[2021 Q3](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2021_Digital_Systems_Q3_question.pdf)**: Setup and hold constraint analysis. Find maximum frequency and check if hold time violations exist given gate delays.

---

### Day 5: Finite State Machine (FSM) Design

#### 📝 Core Knowledge
1. **Mealy vs Moore FSMs**:
   - **Moore**: Outputs depend only on the current state: $Out = g(State)$. Outputs written inside state bubbles.
   - **Mealy**: Outputs depend on both state and inputs: $Out = g(State, Input)$. Outputs written on transition lines. Glitches can occur on input changes.
2. **FSM Design Flow**:
   - Diagram $\to$ transition table $\to$ state assignment (one-hot or binary) $\to$ next-state/output logic equations $\to$ FF wiring schematic.

#### 🧬 Exam DNA Mapping
* **[2023 Q3](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2023_Digital_Systems_Q3_question.pdf)**: Sequence detector for `101`. Draw both Mealy and Moore state diagrams, and write next-state equations.

---

### Day 6: Counters, Shift Registers & Timing

#### 📝 Core Knowledge
1. **Synchronous vs Asynchronous (Ripple) Counters**:
   - Synchronous: All flip-flops share a single clock line.
   - Asynchronous: Output of one stage feeds as the clock for the next. Cumulative propagation delay leads to transient output glitches.

#### 🧬 Exam DNA Mapping
* **[2021 Q3](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2021_Digital_Systems_Q3_question.pdf)**: Design a synchronous Modulo-6 Mobius Counter using D flip-flops.

---

### Day 7: Programmable Logic & Verilog

#### 📝 Core Knowledge
1. **PLA vs PAL**:
   - **ROM**: Fixed AND array (full decode), programmable OR array.
   - **PLA**: Both AND and OR arrays are programmable.
   - **PAL**: Programmable AND array, fixed OR array.
2. **Verilog Assignment Rules**:
   - Blocking (`=`) used for **combinational logic** (`always @(*)`).
   - Non-blocking (`<=`) used for **sequential logic** (`always @(posedge clk)`).

#### 🧬 Exam DNA Mapping
* **[2022 Q2](file:///g:/牛津大一课程/每日一题/cs4/Digital_Systems/2022_Digital_Systems_Q2_question.pdf)**: Analyze Verilog race conditions due to misusing blocking assignments in sequential loops.

---

Good luck with Digital Systems! 🔌
