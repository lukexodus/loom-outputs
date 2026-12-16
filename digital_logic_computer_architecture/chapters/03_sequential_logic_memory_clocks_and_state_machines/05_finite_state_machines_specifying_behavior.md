## Finite State Machines: Specifying Behavior

### Advance Organizer

You have built two kinds of hardware:

- **Combinational circuits** (gates, multiplexers, adders), whose outputs depend only on the inputs present now.
- **Storage** (latches, flip-flops, registers), which keeps bits from earlier.

This unit combines them as an idea: a system whose response depends on **what happened before**. The tool for describing it is the **finite state machine (FSM)**. "Finite" means it has a fixed, limited number of situations it can remember, and "machine" means it follows rules step by step.

You will write the behavior down completely, on paper. The next unit turns that description into a circuit.

**Two refreshers:**

- A **D flip-flop** stores one bit. It takes in a new value at the rising clock edge and holds it until the next one.
- A **trace table** records, one step at a time, the values before and after each step.

In this unit, **one step means one clock tick**, and each step delivers exactly one input.

> [!question] Entry Prediction  
> A subway turnstile starts locked. A coin unlocks it, and pushing through locks it again.
>
> 1. Two identical turnstiles are each pushed right now. One lets the person through and the other does not. How is that possible?
> 2. Starting locked, the events are: coin, coin, push, push. After each event, is the turnstile open?

> [!check]- Answer & Why
>
> 1. They have different **histories**. One was paid and the other was not. The push is the same, so each turnstile must be remembering something.
> 2. Open, open, locked, locked. The second coin changes nothing, because the turnstile only remembers *whether* it is paid, not *how many* coins it received. So the second push is refused.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete machine

The turnstile needs to remember only one of two situations: **Locked** or **Unlocked**. Each remembered situation is a **state**.

An event that arrives is an **input**: here, `coin` or `push`. A move from one state to another (or back to the same one) in response to an input is a **transition**. What the machine shows to the outside is its **output**: here, `OPEN` is 0 or 1.

#### Step 2: The picture

A **state diagram** draws each state as a node and each transition as an arrow labeled with its input. The arrow from the black dot marks the **start state**, where the story begins.

```mermaid
stateDiagram-v2
    direction LR
    state "Locked (OPEN=0)" as L
    state "Unlocked (OPEN=1)" as U
    [*] --> L
    L --> U : coin
    L --> L : push
    U --> U : coin
    U --> L : push
```

An arrow that returns to its own state is a **self-loop**. It means "this input arrived, and the remembered situation stays the same."

#### Step 3: The table

A **state table** holds the same information as a grid: one row per state, one column per input value.

| Current state | Next state on `coin` | Next state on `push` | `OPEN` |
| --- | --- | --- | --- |
| **Locked** (start) | Unlocked | Locked | 0 |
| **Unlocked** | Unlocked | Locked | 1 |

#### Step 4: Predicting behavior with a trace

To predict outputs, start in the start state. For each input, find the row for the current state and the column for the input. The cell gives the next state, which becomes the current state for the following step.

| Step | State before | Input | State after | `OPEN` after |
| --- | --- | --- | --- | --- |
| 1 | Locked | push | Locked | 0 |
| 2 | Locked | coin | Unlocked | 1 |
| 3 | Unlocked | coin | Unlocked | 1 |
| 4 | Unlocked | push | Locked | 0 |
| 5 | Locked | push | Locked | 0 |

Steps 1 and 4 have the **same input** (push) but start in **different states**. In step 4 the person gets through; in step 1 they do not.

#### Step 5: The general rule

An FSM is fully specified when you have listed all of these:

1. A finite set of **states**.
2. The possible **input values**.
3. One **start state**.
4. For **every** pair of (state, input value), **exactly one** next state.
5. The **outputs**, and what they depend on.

---

### Worked Example: Detecting the Pattern 101

**Behavior in plain language:** one bit $x$ arrives per step. Output $z = 1$ whenever the three most recent bits are `101`. Matches may **overlap**, so `10101` contains two matches that share the middle `1`.

#### Decide what to remember

Storing the whole input history is impossible, since it grows forever. Ask instead: **how far along toward `101` am I?**

A **tail** of the input means its last few bits. The state records the longest tail that is also a beginning of `101`.

| State | Meaning |
| --- | --- |
| S0 | No useful progress |
| S1 | The tail is `1` |
| S2 | The tail is `10` |
| S3 | The tail is `101` (match) |

#### Fill in every arrow, with a reason

For each state, append a 0, then a 1, and ask which row of the table above now applies.

| From | Input | Tail becomes | Go to | Why |
| --- | --- | --- | --- | --- |
| S0 | 0 | `0` | S0 | `101` cannot begin with 0 |
| S0 | 1 | `1` | S1 | First bit matched |
| S1 | 0 | `10` | S2 | Second bit matched |
| S1 | 1 | `11` | S1 | The newest `1` can still start a match |
| S2 | 0 | `100` | S0 | No tail of `100` begins `101` |
| S2 | 1 | `101` | S3 | Match |
| S3 | 0 | `1010` | S2 | The tail `10` is still useful |
| S3 | 1 | `1011` | S1 | The tail `1` is still useful |

```mermaid
stateDiagram-v2
    direction LR
    state "S0 (z=0)" as S0
    state "S1 (z=0)" as S1
    state "S2 (z=0)" as S2
    state "S3 (z=1)" as S3
    [*] --> S0
    S0 --> S0 : 0
    S0 --> S1 : 1
    S1 --> S2 : 0
    S1 --> S1 : 1
    S2 --> S0 : 0
    S2 --> S3 : 1
    S3 --> S2 : 0
    S3 --> S1 : 1
```

#### Trace the input `1 1 0 1 0 1 0 0`

| Step | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Input $x$ | 1 | 1 | 0 | 1 | 0 | 1 | 0 | 0 |
| State before | S0 | S1 | S1 | S2 | S3 | S2 | S3 | S2 |
| State after | S1 | S1 | S2 | S3 | S2 | S3 | S2 | S0 |
| $z$ after | 0 | 0 | 0 | **1** | 0 | **1** | 0 | 0 |

Check against the raw bits: bits 2–4 are `101`, and bits 4–6 are `101`. Both overlapping matches were found.

---

### Moore versus Mealy Outputs

The detector above is a **Moore machine**: the output depends on the **state only**. That is why $z$ is written inside each node.

A **Mealy machine** lets the output depend on the **state and the current input**. The output is then written on the arrow, as `input / output`.

For `101`, a Mealy machine does not need S3. When it is in "seen `10`" and the input is 1, it can announce the match immediately.

```mermaid
stateDiagram-v2
    direction LR
    state "A: no progress" as A
    state "B: seen 1" as B
    state "C: seen 10" as C
    [*] --> A
    A --> A : 0 / 0
    A --> B : 1 / 0
    B --> C : 0 / 0
    B --> B : 1 / 0
    C --> A : 0 / 0
    C --> B : 1 / 1
```

| Current state | $x=0$: next / $z$ | $x=1$: next / $z$ |
| --- | --- | --- |
| **A** (start) | A / 0 | B / 0 |
| **B** | C / 0 | B / 0 |
| **C** | A / 0 | B / **1** |

#### The difference you can see: timing

Here is the same input, showing each output **during** the step, while that step's bit is present and before the clock edge moves the state.

| Step | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Input $x$ | 1 | 1 | 0 | 1 | 0 | 1 | 0 | 0 |
| Mealy $z$ | 0 | 0 | 0 | **1** | 0 | **1** | 0 | 0 |
| Moore $z$ | 0 | 0 | 0 | 0 | **1** | 0 | **1** | 0 |

The Mealy output reports the match while the last `1` is arriving. The Moore machine must first move into S3, so its output appears one step later.

|  | Moore | Mealy |
| --- | --- | --- |
| Output depends on | State | State and current input |
| Written | In the node | On the arrow |
| Output can change | When the state changes | When the state **or input** changes |
| States for this detector | 4 | 3 |

The trade-off: Mealy responds earlier and can use fewer states, but a brief unwanted change on the input can show up directly at the output.

---

### First-Principles Mechanism & Misconceptions

#### Why states work

A circuit cannot look back in time. At any step it has only two sources of information: the input present **now**, and bits it **stored earlier**. The state is those stored bits, a summary of the past that keeps just enough to decide all future behavior.

Two histories may share a state only if no future input could ever require them to behave differently. For the `101` detector, the histories `1` and `0011` both belong in S1, because both have made the same progress.

#### Misconception 1: "The state is the same thing as the current input"

> [!question] Predict  
> The Mealy `101` detector receives $x = 1$. What is $z$?

> [!check]- Answer & Why  
> **It cannot be determined from the input alone.** In state A or B, $z = 0$. In state C, $z = 1$.
>
> **Refute:** if state and input were the same thing, equal inputs would always give equal results.
>
> **Repair:** the **input** is what arrives now. The **state** is what was remembered from before. Together they determine the next state.

#### Misconception 2: "Cases I did not draw can be ignored"

> [!question] Predict  
> Someone leaves out the S2 arrow for input 0 in the Moore detector, assuming "nothing happens, so stay in S2." What does the machine output for `1 0 0 1`?

> [!check]- Answer & Why  
> The states go S1, S2, **S2**, S3, so $z$ becomes 1. This is a **false alarm**, because `1001` does not contain `101`.
>
> **Refute:** "stay here" is not a neutral blank. It is a specific transition, and here it is the wrong one. Guessing "go back to S0" is not safe either: used for the missing S1 arrow on input 1, it makes the machine miss the match in `1101`.
>
> **Repair:** the input arrives whether or not you drew it, and the circuit will hold *some* state after the clock edge. You must choose that state. Every state needs exactly one outgoing transition for every input value.

A quick completeness check:

$$
\text{transitions} = \text{number of states} \times \text{number of input values}
$$

The Moore detector needs $4 \times 2 = 8$. A matching count is not enough by itself, so also confirm that no state has two arrows for the same input.

#### Boundary condition: finite memory

A register of $n$ bits has only $2^n$ patterns, so it can tell apart at most $2^n$ states.

Suppose a machine with 4 states must report the **exact** number of 1s seen so far, with no upper limit. The counts 0, 1, 2, 3, 4 are five different histories but there are only four states, so two counts must share one. From then on the machine cannot tell them apart. The same argument defeats **any** fixed number of states.

So an FSM **cannot count without bound**. It can count up to a chosen limit ("0, 1, 2, 3 or more"), or track a repeating property such as even or odd, for input of any length.

The other assumption to remember is **one input value per step**. If a coin and a push could arrive in the same step, "both" and "neither" would be input values too, and each state would need a transition for them.

---

### Contrasting Cases

| Behavior | What must be remembered | Verdict |
| --- | --- | --- |
| Turnstile | Paid or not | FSM, 2 states |
| Is the number of 1s so far odd? | Even or odd | FSM, 2 states, any input length |
| Last three bits equal `101`? | Progress toward the pattern | FSM, 4 states (Moore) or 3 (Mealy) |
| Full adder | Nothing, since all three input bits are present now | Combinational; no history needed |
| Exact total of 1s, no limit | A number that grows forever | **Not an FSM** |

Notice that "long input" is not the problem. The odd/even machine handles a billion bits with two states. The problem is when the **amount that must be remembered** keeps growing.

---

### Faded Example: Detect 110

Output $z = 1$ (Moore) when the three most recent bits are `110`.

> [!question] Complete the table, then trace  
> The states are T0 (no progress), T1 (tail `1`), T2 (tail `11`), T3 (tail `110`).
>
| State | $x=0$ | $x=1$ | $z$ |
| --- | --- | --- | --- |
| T0 (start) | T0 | T1 | 0 |
| T1 | ? | T2 | 0 |
| T2 | T3 | ? | 0 |
| T3 | T0 | ? | ? |
>
> Then give $z$ after each bit of `1 1 1 0 1 1 0`.

> [!check]- Answer & Why
>
| State | $x=0$ | $x=1$ | $z$ |
| --- | --- | --- | --- |
| T0 | T0 | T1 | 0 |
| T1 | **T0** | T2 | 0 |
| T2 | T3 | **T2** | 0 |
| T3 | T0 | **T1** | **1** |
>
> - T1 on 0: the tail `10` does not begin `110`, so all progress is lost.
> - T2 on 1: the tail `111` still ends in `11`, so two bits remain matched.
> - T3 on 1: the tail `1101` ends in `1`, one bit of progress.
>
> States visited: T1, T2, T2, T3, T1, T2, T3. Outputs: **0 0 0 1 0 0 1**.

---

### Exit Check (Unassisted Production)

Answer on paper before opening any key.

> [!question] 1. Mechanism recall  
> In your own words: what is a state, why must every state have a transition for every input value, and what separates Moore from Mealy?

> [!check]- Answer & Why
>
> - A state is the stored summary of past inputs that is needed to decide future behavior.
> - Every input value can arrive in any state, and the machine will be in some state after the step. An unlisted case leaves that choice undecided.
> - Moore output depends on the state only. Mealy output depends on the state and the current input.

> [!question] 2. Discrimination  
> Which of these can be an FSM? For each that can, give the number of states.
>
> - (a) Output 1 when the count of 1s so far is a multiple of 3.
> - (b) Output 1 when the count of 0s so far equals the count of 1s.

> [!check]- Answer & Why
>
> - **(a) Yes, 3 states.** Only the remainder after dividing the count by 3 matters (0, 1, or 2). A 1 advances the remainder and wraps from 2 to 0; a 0 leaves it alone. Zero counts as a multiple of 3, so the start state outputs 1.
> - **(b) No.** You must remember the difference between the two counts, which can grow without limit. Any fixed number of states will eventually merge two different differences.

> [!question] 3. Predict outputs  
> The start state is Q.
>
| State | $x=0$: next / $z$ | $x=1$: next / $z$ |
| --- | --- | --- |
| Q | Q / 0 | R / 1 |
| R | Q / 1 | R / 0 |
>
> Give the outputs for `0 1 1 0 1`. Is this Moore or Mealy, and what does it detect?

> [!check]- Answer & Why  
> Outputs: **0 1 0 1 1**, with states after each step Q, R, R, Q, R.
>
> It is **Mealy**, because within one state the output differs depending on $x$. It detects a **change**: $z = 1$ when the current bit differs from the previous one. Q means "previous bit was 0" and R means "previous bit was 1". The start state treats the missing earlier bit as 0.

> [!question] 4. Novel transfer  
> A vending machine takes 5-unit and 10-unit coins, one per step. An item costs 15. Output `RELEASE` = 1 (Moore) once at least 15 has been paid. No change is given and extra money is not carried over. The next coin after a release starts a new purchase.
>
> Write the full state table. Then give `RELEASE` after each of: 10, 10, 5, 10.

> [!check]- Answer & Why  
> Remember only the amount paid toward the current item.
>
| State | on 5 | on 10 | `RELEASE` |
| --- | --- | --- | --- |
| Paid0 (start) | Paid5 | Paid10 | 0 |
| Paid5 | Paid10 | Done | 0 |
| Paid10 | Done | Done | 0 |
| Done | Paid5 | Paid10 | 1 |
>
> Outputs: **0, 1, 0, 1**, with states Paid10, Done, Paid5, Done.
>
> All $4 \times 2 = 8$ transitions are filled. Done cannot be merged with Paid0: both treat the next coin the same way, but their outputs differ, and in a Moore machine the output belongs to the state.

> [!question] 5. Spiral link: state and trace tables  
> Read this loop, with `bits = [1, 1, 0, 1]`:
>
> 
>
```python
odd = 0
for x in bits:
    odd = odd ^ x    # ^ means XOR
```
>
> Which variable is the state and which is the input? Make a before-and-after trace, then say what the loop computes.

> [!check]- Answer & Why  
> `odd` is the **state**, because it is carried from one step to the next. `x` is the **input**, a new value each step.
>
| Step | `odd` before | `x` | `odd` after |
| --- | --- | --- | --- |
| 1 | 0 | 1 | 1 |
| 2 | 1 | 1 | 0 |
| 3 | 0 | 0 | 0 |
| 4 | 0 | 1 | 1 |
>
> The loop tracks whether the number of 1s so far is odd. It is the 2-state FSM from the contrasting cases, written as code. Your trace table was already an FSM trace.

---

### Retention Anchors

**Primitives**

- **State:** what is remembered from the past.
- **Input:** what arrives now.
- **Transition:** (state, input) → next state.
- **State table:** every state against every input value.
- **Moore:** output from state. **Mealy:** output from state and input.

**Causal edges**

- The future depends on history → the history must be summarized in stored bits.
- Finite bits → finite states → no unbounded counting.
- Mealy reads the current input → it can respond one step earlier than the matching Moore machine, and input changes can reach its output directly.
- A missing transition → undecided behavior → possible false alarms or missed detections.

**Refuted**

- ✗ "State and input are the same." The same input can give different results in different states.
- ✗ "Undrawn cases can be ignored." Every state needs exactly one transition per input value.
