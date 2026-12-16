## Synthesizing an FSM from Truth Tables

### Advance Organizer

**Goal.** Turn a behavior such as "raise a flag when the input shows 1, 0, 1" into a working circuit of gates and flip-flops, then prove cycle by cycle that it works.

**Prerequisite refreshers**

- **Finite state machines (ch03.it05):** an FSM is described by a finite set of states, the transitions between them for each input, and outputs that depend on the state alone (Moore) or on the state and the current input (Mealy).
- **Karnaugh maps (ch01.it05):** a K-map places truth-table outputs in Gray-code order so you can circle power-of-two groups of 1s, using don't-cares (marked `d`) when they help.

**When this procedure applies**

- The output depends on **history**, not only on the present input.
- The history that matters fits into a **finite** number of states.
- The input is read **once per clock cycle** and holds steady around the moment it is read.

**Three new ideas**

| Term | Plain meaning |
| --- | --- |
| **State encoding** | Giving each state name its own bit pattern |
| **Next-state and output logic** | Gates that compute the next pattern to store, and the outputs |
| **Reset to a known state** | Forcing the stored pattern to a chosen value before trusting the machine |

> [!question] Entry Prediction
>
> 1. A D flip-flop's D input is driven by gates. Halfway through a clock cycle, those gates change D from 0 to 1. What does the output Q show just after that change?
> 2. A machine stores its state in two flip-flops and has no reset. Which state is it in when power first comes on?

> [!check]- Answer & Why
>
> 1. **Q keeps its old value.** An edge-triggered D flip-flop copies D into Q only at its clock edge (here, the rising edge). Before then, D is only a proposal for the next value.
> 2. **You cannot know.** Each flip-flop may come up as 0 or 1, so any of the four patterns is possible. The arrow marked "start" on a diagram does nothing unless hardware makes it happen.

### Conceptual Why + Worked Example: the 101 detector

#### The job

One input bit $x$ arrives each clock cycle. Output $z$ must be 1 after the machine has received **1, 0, 1** in three consecutive cycles. Matches may **overlap**: in `10101`, the middle 1 ends one match and starts the next.

We build a **Moore** machine, so $z$ depends only on the stored state. It therefore shows up in the cycle *after* the final 1 arrives.

#### Step 1: Write the states and transitions

Each state remembers how much of `101` the recent input has completed.

```mermaid
stateDiagram-v2
    direction LR
    state "S0 / z=0" as S0
    state "S1 / z=0" as S1
    state "S2 / z=0" as S2
    state "S3 / z=1" as S3
    [*] --> S0: reset
    S0 --> S0: x=0
    S0 --> S1: x=1
    S1 --> S1: x=1
    S1 --> S2: x=0
    S2 --> S0: x=0
    S2 --> S3: x=1
    S3 --> S2: x=0
    S3 --> S1: x=1
```

| State | What it remembers | Next if $x=0$ | Next if $x=1$ | $z$ |
| --- | --- | --- | --- | --- |
| S0 | no useful progress | S0 | S1 | 0 |
| S1 | input ends in `1` | S2 | S1 | 0 |
| S2 | input ends in `10` | S0 | S3 | 0 |
| S3 | input ends in `101` | S2 | S1 | 1 |

Look at S3 with $x=0$. The input now ends in `1010`, whose last two bits `10` are already progress, so we go to S2 and not back to S0.

#### Step 2: Encode the states

A circuit cannot store the name "S2". It stores bits. Since $n$ bits give $2^n$ patterns, four states need two bits, so we use two D flip-flops with outputs $Q_1$ and $Q_0$.

| State | S0 | S1 | S2 | S3 |
| --- | --- | --- | --- | --- |
| $Q_1Q_0$ | 00 | 01 | 10 | 11 |

This assignment is our choice. Another assignment would give the same behavior but possibly a different number of gates.

#### Step 3: Turn the state table into a truth table

A D flip-flop's next Q is whatever sits on D at the rising edge. So to move to a state, the gates only need to **put that state's code on D**. The inputs of the truth table are the present code and $x$. The outputs are $D_1D_0$ (the next code) and $z$.

| Row | $Q_1$ | $Q_0$ | $x$ | Move | $D_1$ | $D_0$ | $z$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | S0→S0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | S0→S1 | 0 | 1 | 0 |
| 2 | 0 | 1 | 0 | S1→S2 | 1 | 0 | 0 |
| 3 | 0 | 1 | 1 | S1→S1 | 0 | 1 | 0 |
| 4 | 1 | 0 | 0 | S2→S0 | 0 | 0 | 0 |
| 5 | 1 | 0 | 1 | S2→S3 | 1 | 1 | 0 |
| 6 | 1 | 1 | 0 | S3→S2 | 1 | 0 | 1 |
| 7 | 1 | 1 | 1 | S3→S1 | 0 | 1 | 1 |

This is why the method works: "what happens next" is now an ordinary Boolean function, and any truth table can be built from gates (ch01.it03).

#### Step 4: Minimize each output column

K-map for $D_1$, with columns in Gray-code order:

| $x$ \ $Q_1Q_0$ | 00 | 01 | 11 | 10 |
| --- | --- | --- | --- | --- |
| **0** | 0 | **1** | **1** | 0 |
| **1** | 0 | 0 | 0 | **1** |

- The pair in the top row has $Q_0=1$ and $x=0$, while $Q_1$ varies. It gives $Q_0\overline{x}$.
- The lone 1 has no neighboring 1, so it stays as $Q_1\overline{Q_0}x$.

For $D_0$, the column is 1 in exactly the rows where $x=1$. For $z$, it is 1 exactly in state 11.

$$
D_1 = Q_0\overline{x} + Q_1\overline{Q_0}x \qquad D_0 = x \qquad z = Q_1Q_0
$$

#### Step 5: Add reset and wire it

All four codes are used, yet reset is still needed. If power-up happens to give `11`, the machine announces a `101` that never arrived.

Add an input $r$. While $r=1$, force both D inputs to 0, so the next rising edge loads S0:

$$
D_1 = \overline{r}\,(Q_0\overline{x} + Q_1\overline{Q_0}x) \qquad D_0 = \overline{r}\,x
$$

Why this works: $\overline{r}=0$ makes each AND produce 0, and $\overline{r}=1$ leaves the logic unchanged. This reset acts **at the clock edge**. Many real flip-flops also offer a dedicated reset pin, which we do not need here.

```mermaid
flowchart LR
    x["input x"] --> NS["next-state logic (gates)"]
    r["reset r"] --> NS
    NS -->|"D1, D0"| FF["two D flip-flops"]
    clk["clock"] --> FF
    FF -->|"Q1, Q0 fed back"| NS
    FF -->|"Q1, Q0"| OL["output logic (gates)"]
    OL --> z["output z"]
```

The clock goes **only** to the flip-flops. The feedback loop passes through them, so a new state cannot race around the loop within one cycle.

#### Step 6: Verify cycle by cycle

First apply $r=1$ for one edge. Then set $r=0$ and feed `1 1 0 1 0 1 0 0`. Each row shows the values during one cycle. The "next" column is loaded at the edge that ends it.

| Cycle | $Q_1Q_0$ now | $x$ | $z$ | $D_1D_0$ (next) |
| --- | --- | --- | --- | --- |
| 1 | 00 | 1 | 0 | 01 |
| 2 | 01 | 1 | 0 | 01 |
| 3 | 01 | 0 | 0 | 10 |
| 4 | 10 | 1 | 0 | 11 |
| 5 | 11 | 0 | **1** | 10 |
| 6 | 10 | 1 | 0 | 11 |
| 7 | 11 | 0 | **1** | 10 |
| 8 | 10 | 0 | 0 | 00 |

The pattern `101` ends in cycles 4 and 6, and $z=1$ in cycles 5 and 7. Overlap works.

This stream never exercised rows 0 and 7 of the truth table, so check them directly. Row 0 gives $D_1D_0=00$ and row 7 gives $01$, both as required.

#### Refuting "the state changes as soon as the logic settles"

**Timing diagram (svg_diagram):** follow $D_1$ and $Q_1$ between the clock edges.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 285" role="img" aria-label="D1 changes mid-cycle but Q1 waits for the rising edge (svg_diagram)" style="max-width:100%;height:auto">  
<title>D1 changes mid-cycle but Q1 waits for the rising edge (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.5">  
<line x1="120" y1="28" x2="120" y2="250" />  
<line x1="360" y1="28" x2="360" y2="250" />  
<line x1="600" y1="28" x2="600" y2="250" />  
</g>  
<g fill="none" stroke="currentColor" stroke-width="2">  
<path d="M80 70 H120 V40 H240 V70 H360 V40 H480 V70 H600 V40 H640" />  
<path d="M80 95 H210 V125 H640" />  
<path d="M80 180 H225 V150 H375 V180 H640" />  
<path d="M80 235 H365 V205 H605 V235 H640" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="14">  
<text x="25" y="60">clk</text>  
<text x="25" y="115">x</text>  
<text x="25" y="170">D1</text>  
<text x="25" y="225">Q1</text>  
<text x="120" y="20" text-anchor="middle">edge A</text>  
<text x="360" y="20" text-anchor="middle">edge B</text>  
<text x="600" y="20" text-anchor="middle">edge C</text>  
<text x="292" y="143" text-anchor="middle" font-size="12">D1 is already 1</text>  
<text x="292" y="227" text-anchor="middle" font-size="12">Q1 is still 0</text>  
<text x="240" y="270" text-anchor="middle" font-size="12">state S1 (01)</text>  
<text x="480" y="270" text-anchor="middle" font-size="12">state S2 (10)</text>  
<text x="630" y="270" text-anchor="middle" font-size="12">S0</text>  
</g>  
</svg>

When $x$ falls, $D_1$ rises a gate delay later, but $Q_1$ does not move until edge B. After edge B the new state feeds back and changes $D_1$ again, and that change waits for edge C.

#### Timing check (revisits ch03.it02)

Assume these delays: clock-to-output 40 ps, NOT 10 ps, each AND or OR 20 ps, setup 30 ps. Assume also that $x$ and $r$ arrive early enough.

The longest path from a flip-flop back to a D input is NOT → AND → OR → reset AND, which takes $10+20+20+20=70$ ps.

$$
T_{\min} = 40 + 70 + 30 = 140 \text{ ps}
$$

A shorter clock period would let edge B arrive before D is safely ready.

### Faded Example: a Mealy 101 detector

A Mealy version needs only three states, because $z$ can react to the final 1 while it is still on the input.

| State | Meaning | $x=0$: next, $z$ | $x=1$: next, $z$ |
| --- | --- | --- | --- |
| A = `00` | nothing useful | A, 0 | B, 0 |
| B = `01` | ends in `1` | C, 0 | B, 0 |
| C = `10` | ends in `10` | A, 0 | B, **1** |

Code `11` belongs to no state.

> [!question] Faded Step: finish the synthesis
>
| $Q_1Q_0x$ | $D_1D_0$ | $z$ |
| --- | --- | --- |
| 000 | 00 | 0 |
| 001 | 01 | 0 |
| 010 | **(1)** | **(1)** |
| 011 | 01 | 0 |
| 100 | 00 | 0 |
| 101 | **(2)** | **(2)** |
| 110 | **(3)** | **(3)** |
| 111 | **(3)** | **(3)** |
>
> 4. Use K-maps to find $D_1$, $D_0$ and $z$.
> 5. Add reset.
> 6. Suppose your circuit powers up in `11` with no reset, and then receives $x=0$ followed by $x=1$. What does it do?

> [!check]- Answer & Why  
> **(1)** $D_1D_0=10$, $z=0$. State B with a 0 moves to C.
>
> **(2)** $D_1D_0=01$, $z=1$. State C with a 1 completes the match, and that 1 starts the next one.
>
> **(3)** All don't-cares (`dd`, `d`). We are *assuming* normal operation never reaches `11`.
>
> **4.**
>
> - $D_1 = Q_0\overline{x}$, by pairing the 1 at `010` with the don't-care at `110`.
> - $D_0 = x$, because every $x=1$ cell is 1 or `d`.
> - $z = Q_1x$, by pairing the 1 at `101` with the don't-care at `111`.
>
> **5.** $D_1 = \overline{r}\,Q_0\overline{x}$ and $D_0 = \overline{r}\,x$.
>
> **6.** From `11` with $x=0$: $D_1D_0=10$ and $z=0$, so it moves to C as if it had just seen `10`. Then $x=1$ gives $z=1$. It reports `101` after receiving only `01`. The don't-cares did not remove behavior for `11`. They let the minimization **choose it for you**.

### Boundary Conditions & Failure Modes

#### Unused codes can occur

**Misconception:** "No arrow leads to `11`, so the machine can never be there."

Arrows describe moves made by correctly operating logic. Power-up, or an electrical disturbance, can leave any bit pattern in the flip-flops. You have two defenses:

| Defense | How | Trade-off |
| --- | --- | --- |
| Reset | Load a legal state before use | Does not help if the state is disturbed later |
| Define unused codes | Replace `d` with a move to a safe state | Usually costs more gates |

For the Mealy detector, sending `11` to A with $z=0$ gives $D_1=\overline{Q_1}Q_0\overline{x}$, $D_0=x(\overline{Q_1}+\overline{Q_0})$ and $z=Q_1\overline{Q_0}x$.

Reset takes effect only at an edge. Before that first edge, ignore the outputs.

#### Inputs that change at arbitrary times

A button press does not wait for your clock. If $x$ changes inside the setup and hold window, a flip-flop may hover between 0 and 1 for a while before settling. Different parts of the logic may also disagree about what $x$ was.

In the Moore detector at S1 (`01`), the old $x=1$ calls for `01` and the new $x=0$ calls for `10`. If $D_1$ reflects the new value while $D_0$ still reflects the old one, the machine loads `11` and falsely reports a match.

**Fix:** pass $x$ through two D flip-flops in a chain, on the same clock, and let the logic read only the second one. These are **synchronizing flip-flops**. The first has a full cycle to settle before the second samples it.

This adds a delay of roughly one to two cycles and makes failure very unlikely, though not impossible. It also cannot catch a pulse that begins and ends between two edges.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: count 1s in groups of three  
> Design a Moore machine with input $x$ and reset $r$. It tracks the number of 1s received since reset, divided by 3. Output $z=1$ exactly when the remainder is 2.
>
> Use states T0, T1, T2 (the remainder), encoded `00`, `01`, `10`.
>
> 1. Write the next-state and output truth table.
> 2. Minimize, using don't-cares for `11`, then add reset.
> 3. Starting in T0, trace $x$ = `1 0 1 1 1`.
> 4. Without a reset, what happens if it powers up in `11` and $x$ stays 0?

> [!check]- Answer & Why  
> **1.** A 1 advances the remainder and a 0 holds it.
>
| $Q_1Q_0x$ | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D_1D_0$ | 00 | 01 | 01 | 10 | 10 | 00 | dd | dd |
| $z$ | 0 | 0 | 0 | 0 | 1 | 1 | d | d |
>
> **2.** $D_1=\overline{r}\,(Q_1\overline{x}+Q_0x)$, $D_0=\overline{r}\,(Q_0\overline{x}+\overline{Q_1}\,\overline{Q_0}x)$, $z=Q_1$.
>
> **3.**
>
| Cycle | State | $x$ | $z$ | Next |
| --- | --- | --- | --- | --- |
| 1 | T0 | 1 | 0 | T1 |
| 2 | T1 | 0 | 0 | T1 |
| 3 | T1 | 1 | 0 | T2 |
| 4 | T2 | 1 | 1 | T0 |
| 5 | T0 | 1 | 0 | T1 |
>
> The final state is T1. Four 1s arrived, and 4 divided by 3 leaves remainder 1, which agrees.
>
> **4.** With $r=0$ and $x=0$: $D_1=1$ and $D_0=1$. It stays in `11` **forever**, with $z=1$. An unused code can be a trap, not merely a one-cycle glitch.

> [!question] Transfer: the flickering lamp  
> A colleague wants each button press to toggle a lamp. They use one flip-flop $L$ (the lamp) with $D_L = L \oplus b$, where $b$ is the button wired straight in. There is no reset. A press lasts many clock cycles.
>
> 1. Name three separate faults.
> 2. Redesign it. Write the state bits and next-state equations.

> [!check]- Answer & Why  
> **1. Faults**
>
> - The lamp toggles on **every cycle** while the button is held, because the circuit responds to the level of $b$ and not to the moment it changes from 0 to 1.
> - $b$ changes at arbitrary times and is not synchronized.
> - $L$ has no known starting value.
>
> **2. Redesign.** First pass $b$ through two synchronizing flip-flops, giving $s$. To recognize a new press, the machine must remember the previous value of $s$. Call that bit $P$. The state is $(L, P)$, and a new press means $s=1$ and $P=0$.
>
> $$
> D_L = \overline{r}\,\big(L \oplus (s\,\overline{P})\big) \qquad D_P = \overline{r}\,s
> $$
>
> The output is the lamp bit $L$ itself.
>
> **Check** with $s$ = `0 1 1 1 0`, starting from $L=0$, $P=0$: after each edge, $L$ = `0 1 1 1 1`. The press toggles the lamp exactly once.
>
> **One subtlety:** if the button is already held when reset is released, $P=0$ makes this look like a new press. Whether that is acceptable depends on what the lamp is for.

### Retention Anchors

**Decision triggers**

- "The answer depends on what came before" → you need state.
- "How many flip-flops?" → the smallest $n$ with $2^n \ge$ the number of states, for a binary-style encoding like the ones here.
- "Input comes from a person or another clock" → synchronize it first.

**The recipe:** states → codes → truth table → K-maps → flip-flops and reset → cycle trace.

**Invariants**

- $Q$ is the present state. $D$ is the proposed next state.
- State changes at the clock edge, not when the gates settle.
- Moore outputs read only $Q$. Mealy outputs read $Q$ and the input.

**Error traps**

| Trap | Check |
| --- | --- |
| Treating $D$ as already stored | Draw the edge between "now" and "next" |
| Skipping reset because every code is used | Power-up can still pick the wrong *legal* state |
| Forgetting what don't-cares did | Substitute each unused code into your final equations |
| Losing overlapping matches | Ask what useful suffix remains after a match |
| Testing only one friendly stream | Confirm every truth-table row |
