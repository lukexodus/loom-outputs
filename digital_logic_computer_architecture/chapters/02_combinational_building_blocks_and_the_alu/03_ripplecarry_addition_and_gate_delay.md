## Ripple-Carry Addition and Gate Delay

### Advance Organizer

**Where you are:** Chapter 2, building blocks for the ALU (arithmetic logic unit, the part of a processor that calculates).

**What you bring:**

- **Full adder:** it adds three bits ($A$, $B$, and a carry coming in) and produces a sum bit and a carry going out.
- **Time units:** $1\text{ ns} = 1000\text{ ps}$, and a rate is 1 divided by the time per item.
- **Gate tracing:** you can follow 0s and 1s through a network of gates. Here you will also record *when* each value changes.

**The problem:** one full adder handles one column of bits. Real numbers have many columns, and gates take time to respond. So how do we add whole words, and how long must we wait before the answer can be trusted?

**Notation:** $A = A_3A_2A_1A_0$, where $A_0$ is the least significant bit. $C_i$ is the carry **into** column $i$. In expressions, $\cdot$ means AND, $+$ means OR, and $\oplus$ means XOR.

> [!question] Entry Prediction  
> A 4-bit adder built from gates is showing sum `0000`. At time 0 you apply $A = 0111$ (seven) and $B = 0001$ (one).
>
> Will all four sum bits become correct at the same instant? Could the output briefly show a number that is neither 0 nor 8? Commit to an answer and a reason.

> [!check]- Answer & Why  
> The bits do **not** all become correct together, and the output does pass through other numbers. With the gate timing used below, it shows 0, then 6, then 4, then 0, then 8. A higher column cannot finish until the carry from the columns below has physically reached it.

### Concrete-to-Abstract Model

#### Start with column addition

```text
carries:   1 1 1 0      (C3 C2 C1 C0)
A:         0 1 1 1      = 7
B:       + 0 0 0 1      = 1
           -------
sum:       1 0 0 0      = 8
```

Column 0 makes a carry. That carry causes column 1 to carry, which causes column 2 to carry, which finally changes column 3.

#### Turn each column into a full adder

A **ripple-carry adder** is a chain of full adders, one per column, where each carry-out is wired to the next carry-in. Each full adder in the chain is called a **stage**. The diagram runs from column 0 on the left, which is the reverse of how we write the number.

```mermaid
flowchart LR
    C0["C0 = 0"] --> F0["Stage 0<br/>A0=1, B0=1<br/>S0=0"]
    F0 -->|"C1 = 1"| F1["Stage 1<br/>A1=1, B1=0<br/>S1=0"]
    F1 -->|"C2 = 1"| F2["Stage 2<br/>A2=1, B2=0<br/>S2=0"]
    F2 -->|"C3 = 1"| F3["Stage 3<br/>A3=0, B3=0<br/>S3=1"]
    F3 -->|"C4 = 0"| OUT["Carry-out C4<br/>(worth 16)"]
```

#### Look inside one stage

Each stage is two half adders plus an OR gate. We name the internal wires so we can time them.

| Wire | Gate | Plain meaning |
| --- | --- | --- |
| $P_i = A_i \oplus B_i$ | XOR | exactly one input bit is 1, so an incoming carry will be passed on |
| $G_i = A_i \cdot B_i$ | AND | this column creates a carry by itself |
| $S_i = P_i \oplus C_i$ | XOR | the sum bit |
| $H_i = P_i \cdot C_i$ | AND | an incoming carry is being passed on |
| $C_{i+1} = G_i + H_i$ | OR | carry out: created here or passed on |

```mermaid
flowchart LR
    AB["Ai, Bi"] --> X1["XOR: Pi"]
    AB --> A1["AND: Gi"]
    X1 --> X2["XOR: Si"]
    CIN["Carry in Ci"] --> X2
    X1 --> A2["AND: Hi"]
    CIN --> A2
    A1 --> OR["OR: carry out"]
    A2 --> OR
```

#### Give every gate a delay

A gate's **propagation delay** is the time from a change at its input to the resulting change at its output. A whole circuit also has a propagation delay: the time from applying inputs until the outputs stop changing. An output that has stopped changing has **settled**.

For now, assume **every gate takes 100 ps**, wires take no time, and all inputs arrive at time 0. These are simplifications.

Every gate is working all the time. At each moment, its output reflects what its inputs were 100 ps earlier.

#### Trace 7 + 1 through time

Before time 0, all inputs and outputs are 0.

| Time (ps) | $C_1$ | $C_2$ | $C_3$ | $S_3S_2S_1S_0$ | Reads as | What just happened |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0000 | 0 | inputs applied |
| 100 | 0 | 0 | 0 | 0000 | 0 | $P$ and $G$ wires update |
| 200 | **1** | 0 | 0 | 0110 | 6 | sums computed with no carries yet |
| 300 | 1 | 0 | 0 | 0100 | 4 | $C_1$ corrects $S_1$ |
| 400 | 1 | **1** | 0 | 0100 | 4 | carry leaves stage 1 |
| 500 | 1 | 1 | 0 | 0000 | 0 | $C_2$ corrects $S_2$ |
| 600 | 1 | 1 | **1** | 0000 | 0 | carry leaves stage 2 |
| 700 | 1 | 1 | 1 | **1000** | **8** | $C_3$ corrects $S_3$ |

The carry "ripples" upward, one stage at a time. No gate is faulty at 200 ps. Each gate has correctly processed the values that had reached it.

#### Find the worst case

The table above is for one input pair. A designer needs a waiting time that works for **every** input. Use this rule on each gate:

$$
\text{latest output time} = \text{latest of its input times} + \text{its own delay}
$$

| Stage | $P, G$ ready | $S_i$ ready | $H_i$ ready | $C_{i+1}$ ready |
| --- | --- | --- | --- | --- |
| 0 | 100 | 200 | 200 | 300 |
| 1 | 100 | 400 | 400 | 500 |
| 2 | 100 | 600 | 600 | 700 |
| 3 | 100 | 800 | 800 | **900** |

The **critical path** is the input-to-output route with the largest total delay. Here it runs:

$$
A_0 \to P_0 \to H_0 \to C_1 \to H_1 \to C_2 \to H_2 \to C_3 \to H_3 \to C_4
$$

That is 9 gates, or 900 ps. Why did 7 + 1 finish in 700 ps? Its carry was *created* at $G_0$, a shortcut that skips one gate, and it stopped at column 3. The 900 ps route is exercised by, for example, $1111 + 0000$ with $C_0 = 1$.

**The pattern (invariant):** with equal gate delay $d$ and $n$ stages, the worst-case times are

$$
S_{n-1}: 2n \cdot d \qquad C_n: (2n+1) \cdot d
$$

Each extra column adds $2d$ to the longest path: one AND and one OR.

At 900 ps per addition, doing additions strictly one after another gives at most $1 / (0.9\text{ ns}) \approx 1.11$ billion per second.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: unequal gate delays

Now let XOR take **150 ps**, and AND and OR take **100 ps**. Find when $C_2$ is ready in the worst case.

| Step | Calculation | Why |
| --- | --- | --- |
| $P_0$ | $0 + 150 = 150$ | its inputs arrive at 0 |
| $G_0$ | $0 + 100 = 100$ | same inputs, faster gate |
| $H_0$ | $\max(150, 0) + 100 = 250$ | must wait for $P_0$, the later input |
| $C_1$ | $\max(100, 250) + 100 = 350$ | $H_0$ is later than $G_0$ |
| $S_0$ | $\max(150, 0) + 150 = 300$ | XOR of $P_0$ and $C_0$ |
| $S_1$ | $\max(150, 350) + 150 = 500$ | waits for the carry, not for $P_1$ |
| $H_1$ | $\max(150, 350) + 100 = 450$ | waits for the carry |
| $C_2$ | $\max(100, 450) + 100 = 550$ | $H_1$ is later than $G_1$ |

To **recover the path**, start at the output and repeatedly step back to whichever input arrived last: $C_2 \leftarrow H_1 \leftarrow C_1 \leftarrow H_0 \leftarrow P_0 \leftarrow A_0$ or $B_0$.

#### Faded step A: trace the values

Return to 100 ps for every gate. Start from all zeros and apply $A = 0011$, $B = 0001$, $C_0 = 0$.

| Time (ps) | $C_1$ | $C_2$ | $S_3S_2S_1S_0$ |
| --- | --- | --- | --- |
| 100 | 0 | 0 | 0000 |
| 200 | ? | ? | ? |
| 300 | ? | ? | ? |
| 400 | ? | ? | ? |
| 500 | ? | ? | ? |

> [!check]- Answer & Why
>
| Time (ps) | $C_1$ | $C_2$ | $S_3S_2S_1S_0$ | Why |
| --- | --- | --- | --- | --- |
| 200 | 1 | 0 | 0010 | $S_1$ is computed before the carry arrives |
| 300 | 1 | 0 | 0000 | $C_1$ flips $S_1$ back to 0 |
| 400 | 1 | 1 | 0000 | the carry leaves stage 1 |
| 500 | 1 | 1 | 0100 | $C_2$ sets $S_2$, giving $3 + 1 = 4$ |

#### Faded step B: finish the timing

Using XOR = 150 ps and AND, OR = 100 ps, find $S_2$, $C_3$, $S_3$, and $C_4$. Which output is last?

> [!check]- Answer & Why
>
> - $S_2 = \max(150, 550) + 150 = 700$ ps.
> - $H_2 = 550 + 100 = 650$, so $C_3 = 650 + 100 = 750$ ps.
> - $S_3 = 750 + 150 = 900$ ps.
> - $H_3 = 750 + 100 = 850$, so $C_4 = 850 + 100 = 950$ ps.
>
> $C_4$ is last. Its path goes through one XOR at the start, then an AND and an OR in each of the four stages: $150 + 4 \times 200 = 950$ ps.

#### Misconception repair

**"All output bits become correct at the same instant."** The 7 + 1 trace disproves this: $S_1$ is final at 300 ps, $S_2$ at 500 ps, and $S_3$ at 700 ps. Reading the output at 500 ps gives 0, a wrong answer with no warning attached.

**"Circuit delay is the sum of every gate's delay."** The 4-bit adder has $4 \times 5 = 20$ gates. Adding all of them at 100 ps gives 2000 ps, but the worst case is 900 ps. Gates on separate branches work **at the same time**. Delays add only along a chain where each gate waits for the one before it.

#### Boundary: where this model stops

- **Idealized delays.** Real gate delay depends on the gate type, its number of inputs, how many other gates it drives, temperature, and voltage. Wires take time too. The exact order of temporary wrong values can change.
- **Worst case, not average.** Many input pairs settle early. A weighted average describes typical behavior across a mix of cases, but this adder has no "done" signal, so you must wait long enough for the slowest case.
- **Ripple-carry is one design choice.** You can spend more gates to shorten the path. Substituting $C_1$ into the formula for $C_2$ gives:

$$
C_2 = G_1 + P_1 \cdot G_0 + P_1 \cdot P_0 \cdot C_0
$$

If 3-input AND and OR gates also took 100 ps, $C_2$ would be ready at 300 ps instead of 500 ps. The price is three gates for this step instead of two, with wider inputs. The expressions keep growing for higher carries, and very wide gates are not as fast as small ones.

### Exit Check (Production & Transfer)

Answer all three without looking back.

> [!question] 1. Explain the cause  
> While adding 7 + 1 with 100 ps gates, the sum reads `0110` at 200 ps. Explain why this happens with no faulty gate, and what chain of events must finish before $S_3$ is correct.

> [!check]- Answer & Why  
> At 200 ps, each sum XOR has combined $P_i$ with the carry value it could see 100 ps earlier, which was still 0. The output is therefore the column-by-column sum without carries.
>
> $S_3$ needs $C_3$, which needs $C_2$, which needs $C_1$. The chain is $G_0 \to C_1 \to H_1 \to C_2 \to H_2 \to C_3 \to S_3$: seven gates, so 700 ps. The waiting is caused by **dependence**: each gate on the chain needs the previous result.

> [!question] 2. Transfer to an unfamiliar circuit  
> All inputs arrive at time 0.
>
| Wire | Gate | Delay (ps) |
| --- | --- | --- |
| $W = \lnot A$ (NOT A) | NOT | 50 |
| $X = B \cdot C$ | AND | 100 |
| $Y = W + X$ | OR | 100 |
| $Z = X \oplus D$ | XOR | 150 |
| $F = \text{NAND}(Y, Z)$ | NAND | 100 |
>
> (a) Find the delay and the critical path. (b) Does a 50 ps OR gate speed up the circuit? (c) Starting again from the original, what does an 80 ps XOR do?

> [!check]- Answer & Why  
> **(a)** $W = 50$, $X = 100$, $Y = 200$, $Z = 250$, $F = 350$ ps. The critical path is $B$ or $C \to X \to Z \to F$. Adding all five gates would give 500 ps, which is wrong because some work happens in parallel.
>
> **(b)** No. $Y$ improves to 150 ps, but $F$ still waits for $Z$ at 250 ps. Speeding up a gate off the critical path does not reduce the circuit delay.
>
> **(c)** $Z = 180$ ps, so $Y$ (200 ps) is now the later input and $F = 300$ ps. The saving is 50 ps, not the full 70, because the critical path **moves** to $X \to Y \to F$.

> [!question] 3. Scale it up  
> An 8-bit ripple-carry adder uses 100 ps gates. (a) What is its worst-case delay? (b) With $C_0 = 0$, give an input pair whose carry travels through every column, and say when $C_8$ settles, starting from all zeros.

> [!check]- Answer & Why  
> **(a)** $C_8$ is ready at $(2 \times 8 + 1) \times 100 = 1700$ ps, or 1.7 ns.
>
> **(b)** One choice is $11111111 + 00000001$. Column 0 creates a carry ($G_0 = 1$) and every higher column passes it on ($P_i = 1$). $C_1$ settles at 200 ps, and seven more stages add 200 ps each, giving 1600 ps. It is 100 ps under the bound because the carry starts at $G_0$ and skips the XOR-first route.

### Retention Anchors

**Core primitives**

- **Ripple-carry adder:** full adders chained so each carry-out feeds the next carry-in.
- **Propagation delay:** the time from an input change to the resulting output change.
- **Critical path:** the slowest input-to-output chain.

**Causal edges**

- A higher column depends on the carry below it, so it can settle later.
- A gate's latest output time is its latest input time plus its own delay.
- More columns make a longer carry chain: $2d$ more per column.
- Only shortening the critical path reduces the worst case, and the critical path may then move elsewhere.

**Boundary conditions**

- $(2n+1)d$ assumes this full-adder design, equal gate delays, instant wires, and simultaneous inputs.
- A particular input may settle sooner than the worst-case bound.
- Faster adder designs trade extra or wider gates for a shorter path.
