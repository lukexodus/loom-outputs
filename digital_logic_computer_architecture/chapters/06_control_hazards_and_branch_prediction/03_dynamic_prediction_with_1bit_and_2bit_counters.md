## Dynamic Prediction with 1-Bit and 2-Bit Counters

### Advance Organizer

**Goal:** given a branch's history of outcomes, step a 1-bit and a 2-bit predictor through it by hand and count the wrong guesses.

**Two refreshers:**

- **Static prediction** (ch06.it02) guesses using a fixed rule, such as "backward branches are taken", and resolving a branch earlier in the pipeline shrinks the cost of a wrong guess.
- A **finite state machine** (FSM, ch03.it05) stores a state, computes the next state from that state and an input, and changes only at the clock edge.

**When this applies:** the pipeline must choose which instruction to fetch before it knows whether a branch is **taken** (T, jump to the target) or **not taken** (N, continue to PC + 4). **Dynamic prediction** means guessing from what that branch did earlier in this same run of the program.

**Scope:** we predict only the direction, T or N. Assume the processor already knows that the instruction is a branch and where it goes. The next unit removes that assumption.

### Start with a concrete branch

```c
for (run = 0; run < 2; run++)
    for (i = 0; i < 4; i++)
        total = total + a[i];
```

Suppose the inner loop ends in a backward branch that means "go round again". In each run it is taken three times, then not taken once on exit. Across both runs, its outcome string is **TTTNTTTN**.

> [!question] Entry Prediction  
> A predictor remembers only the last outcome and guesses that it will happen again. It starts by guessing N. TTTNTTTN contains only two N's. How many guesses are wrong?

> [!check]- Answer & Why  
> **Four**, at positions 1, 4, 5 and 8. Each loop exit (position 4 or 8) is a surprise. The exit also overwrites the memory with N, so the first branch of the next run (position 5) is wrong too. Position 1 is wrong because of the starting guess. One unusual outcome can cost two wrong guesses.

### Conceptual Why + Worked Example

#### Where the memory lives

A **branch history table** (BHT) is a small, fast table inside the processor. Each entry holds a few bits describing how a branch has behaved.

The branch's address (its PC) chooses the entry. Instructions here are 4 bytes and aligned, so the lowest two PC bits are always 00. A 4-entry table therefore uses the next two bits, PC bits 3 to 2.

```mermaid
flowchart LR
    PC["Branch PC"] -->|"bits 3..2"| BHT["Branch history table<br/>entries 0 to 3"]
    BHT -->|"stored bits"| G["Guess T or N"]
    R["Branch resolves:<br/>real outcome"] -->|"update same entry"| BHT
```

The guess is read early, and the entry is updated later, when the real outcome is known. In this unit, assume each update finishes before that branch is guessed again.

#### Design 1: the last-outcome (1-bit) predictor

A **last-outcome predictor** stores one bit per entry: 0 means N, 1 means T.

1. **Guess** the stored bit.
2. **Compare** it with the real outcome.
3. **Store** the real outcome, whether or not the guess was right.

#### Design 2: the 2-bit saturating counter

A **2-bit saturating counter** holds a number from 0 to 3. T adds 1 and N subtracts 1. "Saturating" means it stops at the ends: 3 + 1 stays 3, and 0 − 1 stays 0. It guesses T when the value is 2 or 3.

**Four-state anchor diagram:**

```mermaid
stateDiagram-v2
    direction LR
    SN : 00 strong N (guess N)
    WN : 01 weak N (guess N)
    WT : 10 weak T (guess T)
    ST : 11 strong T (guess T)
    SN --> SN : N
    SN --> WN : T
    WN --> SN : N
    WN --> WT : T
    WT --> WN : N
    WT --> ST : T
    ST --> WT : N
    ST --> ST : T
```

**Why two bits help:** from a strong state, one odd outcome only weakens the counter. The guess stays the same unless a second outcome pushes it across the middle.

#### Worked trace of TTTNTTTN

Start states are choices we make here: 1-bit starts at N, and 2-bit starts at WN (01). Each row shows the state **before** the guess. ✗ marks a wrong guess.

| # | Real | 1-bit guess | 2-bit state → guess | Why the 2-bit counter moves |
| --- | --- | --- | --- | --- |
| 1 | T | N ✗ | WN → N ✗ | up to WT |
| 2 | T | T | WT → T | up to ST |
| 3 | T | T | ST → T | stays at the top |
| 4 | N | T ✗ | ST → T ✗ | down only to WT |
| 5 | T | N ✗ | WT → **T** | **still guesses T**, then up to ST |
| 6 | T | T | ST → T | stays |
| 7 | T | T | ST → T | stays |
| 8 | N | T ✗ | ST → T ✗ | down to WT |

**Totals:** 1-bit has 4 wrong guesses, and 2-bit has 3. Row 5 is the whole difference. After the first run, each further run costs the 1-bit design two wrong guesses and the 2-bit design one.

#### Two misconceptions to remove

**"A 2-bit counter reverses its guess after any single miss."** Row 4 disproves this: ST saw one N and still guessed T. The opposite slogan, "it always takes two misses to reverse", is also wrong. From a **weak** state (WN or WT), one miss does reverse the guess, as in row 1.

**"The predictor knows the loop runs 4 times."** It never sees `i < 4`. It receives only the branch's address and outcomes. That is why it is surprised at row 4 and again at row 8. A loop bound typed in by a user would look exactly the same to it, given the same outcomes.

#### The counter as hardware

This reconnects to FSM synthesis (ch03.it06). Call the state bits $S_1 S_0$ and the real outcome $T$ (1 = taken). The guess is simply $S_1$. It depends only on the state, so this is a Moore output.

| $S_1 S_0 T$ | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Next $N_1 N_0$ | 00 | 01 | 00 | 10 | 01 | 11 | 10 | 11 |

$N_1$ is 1 for inputs 011, 101, 110 and 111, which is whenever at least two of the three inputs are 1:

$$
N_1 = S_1 S_0 + S_1 T + S_0 T
$$

### Faded Example

A loop with 3 iterations, run twice, gives **TTNTTN**. Use the same start states (1-bit N, 2-bit WN).

> [!question] Fill rows 4 to 6, then total both designs
>
| # | Real | 1-bit guess | 2-bit state → guess |
| --- | --- | --- | --- |
| 1 | T | N ✗ | WN → N ✗ |
| 2 | T | T | WT → T |
| 3 | N | T ✗ | ST → T ✗ |
| 4 | T | ? | ? |
| 5 | T | ? | ? |
| 6 | N | ? | ? |

> [!check]- Answer & Why
>
| # | Real | 1-bit guess | 2-bit state → guess |
| --- | --- | --- | --- |
| 4 | T | N ✗ (stored the N from row 3) | WT → T (one N only weakened it) |
| 5 | T | T | ST → T |
| 6 | N | T ✗ | ST → T ✗ |
>
> Totals: **1-bit 4, 2-bit 3**.

> [!question] Finish the circuit  
> Using the truth table above, write a sum-of-products expression for $N_0$ and simplify it.

> [!check]- Answer & Why  
> $N_0 = 1$ for $S_1 S_0 T$ = 001, 100, 101 and 111. Pair adjacent cases:
>
> - 001 and 101 give $\overline{S_0}\,T$.
> - 100 and 101 give $S_1\overline{S_0}$.
> - 101 and 111 give $S_1 T$.
>
> $$
> N_0 = S_1\overline{S_0} + \overline{S_0}\,T + S_1 T
> $$
>
> Each pair drops the one variable that changes within it. In hardware, the two bits $N_1 N_0$ are written back into the chosen table entry at a clock edge.

### Boundary Conditions & Failure Modes

#### Strict alternation: TNTNTNTN

The last outcome is always the opposite of the next one, so a 1-bit predictor starting at N gets **all 8 wrong**.

A 2-bit counter depends on where it starts:

| Start | States visited | Wrong out of 8 |
| --- | --- | --- |
| WN | WN, WT, WN, WT, … | 8 |
| WT | WT, ST, WT, ST, … | 4 |

The pattern is perfectly regular, but neither design stores the *order* of past outcomes. More elaborate predictors can use that order.

#### Two branches sharing one entry

The table has no record of which branch wrote an entry. In a 4-entry table, addresses 0x40 and 0x50 both have bits 3 to 2 equal to 00, so they share entry 0.

Let branch A (0x40) always be T and branch B (0x50) always be N, running A, B, A, B. A shared 2-bit counter starting at WN bounces between WN and WT and gets **every guess wrong**. With separate entries, each starting at WN, only A's first guess would be wrong.

Sharing is harmless or even helpful when both branches lean the same way. A larger table makes sharing less likely but cannot rule it out in a large program.

#### "Dynamic" does not mean "always better"

On TTTNTTTN, the static backward-taken rule is wrong only twice (the two exits), beating both designs here because they pay for warm-up. Dynamic prediction earns its hardware on branches whose usual direction cannot be guessed from whether they jump backward or forward.

Some textbooks and processors also wire a 2-bit state machine's arrows differently. Check the diagram you are given before tracing.

### Exit Check (Unassisted Problem & Transfer)

Close the sections above before trying these.

> [!question] Problem: trace and cost  
> The outcome string is **TTNTTTNN**. The 1-bit predictor starts at N, and the 2-bit counter starts at SN (00).
>
> 1. Count the wrong guesses for each.
> 2. With a 2-cycle branch penalty per wrong guess, how many cycles does each lose?

> [!check]- Answer & Why  
> **1-bit:** guesses are N, T, T, N, T, T, T, N. Wrong at positions 1, 3, 4 and 7, for **4**.
>
> **2-bit:** states before each guess are SN, WN, WT, WN, WT, ST, ST, WT. Guesses are N, N, T, N, T, T, T, T. Wrong at 1, 2, 3, 4, 7 and 8, for **6**.
>
> **Cycles lost:** 4 × 2 = **8** and 6 × 2 = **12**.
>
> The 2-bit design does worse here. Starting at SN costs extra warm-up, the early N arrives before the counter has become strong, and the final NN takes it two steps to follow. Extra memory of this kind resists change, which helps only when the change is a one-off.

> [!question] Transfer: a new situation  
> A 2-bit table has **16 entries**, chosen by PC bits 5 to 2. Branch P is at 0x1008 (always T), Q is at 0x1048 (always N), and R is at 0x104C.
>
> 1. Which branches share an entry?
> 2. All counters start at WN. P and Q execute as P, Q, P, Q, P, Q. How many guesses are wrong?
> 3. Does growing the table to 32 entries (bits 6 to 2) separate the pair?

> [!check]- Answer & Why
>
> 1. The low byte 0x08 is 0000 1000, so bits 5 to 2 are 0010 (entry 2). 0x48 is 0100 1000, also entry 2. 0x4C is 0100 1100, giving entry 3. **P and Q share**; R does not.
> 2. **All 6 are wrong.** P moves the shared counter from WN to WT, then Q moves it back to WN, over and over. Each branch is perfectly predictable alone, but each undoes the other's training.
> 3. **Yes.** With bits 6 to 2, 0x08 gives 00010 (entry 2) and 0x48 gives 10010 (entry 18). Bit 6 is where the two addresses differ. Only P's first guess would then be wrong.

### Retention Anchors

**Decision triggers**

- When given an outcome string, first write down the **starting state**. Without it the count is undefined.
- When given several branches, first work out **which entry each one uses**. Then trace each entry in time order.

**Invariants**

- For every row: read the state, guess, compare, then update.
- The 1-bit predictor stores the latest outcome.
- The 2-bit counter moves at most one step per outcome, and its high bit is the guess.

**Common traps**

- Updating before guessing, which makes every guess look right.
- Flipping ST straight to a not-taken guess after one N.
- Assuming that one miss never flips a weak state.
- Assuming the predictor can see the loop bound.
- Assuming that 2-bit always beats 1-bit or a static rule.
