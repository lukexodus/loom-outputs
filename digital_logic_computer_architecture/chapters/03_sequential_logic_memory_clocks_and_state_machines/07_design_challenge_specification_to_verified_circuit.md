## Design Challenge: Specification to Verified Circuit

### Advance Organizer

**Goal.** Start from a few plain sentences about a controller and finish, unaided, with a state table, minimized logic, a circuit, evidence that it behaves, and the fastest safe clock.

**Refreshers**

- **Synthesizing a finite state machine (FSM):** give each state a binary code, store it in D flip-flops, and build logic that computes the next code (the D inputs) and the outputs.
- **Fastest safe clock:** the minimum period is clock-to-output delay + longest logic delay + setup time.
- **Choosing with bits:** a multiplexer picks one of several inputs using select lines, and a decoder turns a binary code into one active line per code.

**Notation.** $Q'$ means NOT $Q$, $\cdot$ means AND, and $+$ means OR.

**When to use this procedure.** Use it when the right output depends on what happened earlier, so the circuit needs memory. If the output depends only on the present inputs, a truth table is enough.

**Two new ideas**

1. **Closing specification gaps.** A *specification* is the statement of what a circuit must do. It has a *gap* when some situation has no stated behavior.
2. **Adversarial testing.** You choose input sequences with the aim of breaking your own design.

```mermaid
flowchart LR
    A["Plain description"] --> B["Close every gap"]
    B --> C["State table"]
    C --> D["Encode and minimize"]
    D --> E["Circuit"]
    E --> F["Attack with traces"]
    F --> G["Check the clock"]
    F -- "bug found" --> B
```

> [!question] Entry Prediction  
> A description says: *"The main road stays green until a car waits on the side road. Then the main road turns yellow and the side road gets green. When the car has gone, the side road turns yellow and the main road gets green again."*
>
> Input $C = 1$ means the sensor sees a car on the side road. A builder writes this table (MG = main green, MY = main yellow, SG = side green, SY = side yellow):
>
| State | Next if C = 0 | Next if C = 1 |
| --- | --- | --- |
| MG | MG | MY |
| MY | (not written) | SG |
| SG | SY | SG |
| SY | MG | (not written) |
>
> The builder tests one car that arrives, waits, and drives through. Everything works. Is the design correct? Give one input sequence that breaks it.

> [!check]- Answer & Why  
> It is not correct. Hold $C = 1$ forever (a parked car or a stuck sensor). The machine goes MG, MY, SG, SG, SG, and so on. The main road stays red forever.
>
> There are also two blank cells. A real circuit has no "blank": its gates output 0 or 1 for every input. Whatever you leave unsaid still gets decided, by accident.
>
> The one-car test passed because it only asked the question the builder already had in mind.

---

### Conceptual Why + Worked Example

#### Why the steps come in this order

A sentence describes a *story*. A circuit needs a *complete rule*: for every state and every input combination, what comes next and what is output.

So you write a **gap grid** (states down the side, input combinations across the top) and fill every cell. Then you ask four questions the grid does not raise by itself:

- What state does the machine start in?
- How long does each state last?
- What if an input does something "impossible", or never changes?
- What must **never** happen, and what must **eventually** happen?

The last answers are your **promises**: statements you can test the design against. Without them, a trace shows what the circuit does but cannot say whether that is wrong.

#### Worked example, step 1: inputs, outputs, and gaps

Inputs are $C$ (car on side road) and $R$ (reset). Outputs are green, yellow, and red lamps for each road.

| Gap | Decision | Reason |
| --- | --- | --- |
| Starting state? | $R = 1$ leads to MG | The main road is the usual case |
| How long is each state? | One clock tick = 10 s | Gives yellow a fixed length |
| Car leaves during MY? | Go to SG anyway | A started change finishes predictably |
| Sensor stuck at 1? | SG lasts exactly one tick | A side car cannot hold the light |
| Car arrives during SY? | Ignore until back in MG | Main gets at least one green tick |

**Promises**

- P1: at least one road is red in every tick.
- P2: without reset, the main road is green again at most 3 ticks after it leaves green.

#### Step 2: the complete state table

| State | Next if C = 0 | Next if C = 1 | Main | Side |
| --- | --- | --- | --- | --- |
| MG | MG | MY | green | red |
| MY | SG | SG | yellow | red |
| SG | SY | SY | red | green |
| SY | MG | MG | red | yellow |

Reset overrides every row and leads to MG. Outputs depend only on the state, so this is a **Moore** machine.

```mermaid
stateDiagram-v2
    [*] --> MG : reset
    MG --> MG : C = 0
    MG --> MY : C = 1
    MY --> SG : any C
    SG --> SY : any C
    SY --> MG : any C
```

#### Step 3: encode and minimize

Four states need 2 bits. Use Gray order, so each step around the loop changes one bit: MG = 00, MY = 01, SG = 11, SY = 10.

Each next-state bit gets its own Karnaugh map (K-map). Reset is left out for now.

| $Q_1Q_0$ | $D_1$ (C=0) | $D_1$ (C=1) | $D_0$ (C=0) | $D_0$ (C=1) |
| --- | --- | --- | --- | --- |
| 00 | 0 | 0 | 0 | 1 |
| 01 | 1 | 1 | 1 | 1 |
| 11 | 1 | 1 | 0 | 0 |
| 10 | 0 | 0 | 0 | 0 |

- $D_1$: the four 1s in rows 01 and 11 form one group, so $D_1 = Q_0$.
- $D_0$: row 01 gives $Q_1'Q_0$. The C=1 cells of rows 00 and 01 give $Q_1'C$. Together, $D_0 = Q_1'(Q_0 + C)$.

Now add reset. Going to MG means loading 00, so force both D inputs to 0 when $R = 1$:

$$
D_1 = R' \cdot Q_0 \qquad D_0 = R' \cdot Q_1' \cdot (Q_0 + C)
$$

Outputs come straight from the state:

- Main: green $= Q_1'Q_0'$, yellow $= Q_1'Q_0$, red $= Q_1$.
- Side: green $= Q_1Q_0$, yellow $= Q_1Q_0'$, red $= Q_1'$.

#### Step 4: the circuit

```mermaid
flowchart LR
    C["C"] --> OR1["OR"]
    R["R"] --> NR["NOT"]
    OR1 --> A1["AND"]
    N1["NOT"] --> A1
    A1 --> A2["AND"]
    NR --> A2
    A2 -- "D0" --> F0["D flip-flop Q0"]
    NR --> A3["AND"]
    A3 -- "D1" --> F1["D flip-flop Q1"]
    F0 -- "Q0" --> OR1
    F0 -- "Q0" --> A3
    F1 -- "Q1" --> N1
    CLK["Clock"] --> F0
    CLK --> F1
    F0 --> OUT["Lamp logic"]
    F1 --> OUT
```

#### Step 5: attack it

There are two different checks, and you need both.

**Check A: does the circuit match the table?** Put all 8 cells through the equations (with $R = 0$).

| State | C | $D_1D_0$ | Table says |
| --- | --- | --- | --- |
| 00 | 0 / 1 | 00 / 01 | MG / MY ✓ |
| 01 | 0 / 1 | 11 / 11 | SG / SG ✓ |
| 11 | 0 / 1 | 10 / 10 | SY / SY ✓ |
| 10 | 0 / 1 | 00 / 00 | MG / MG ✓ |

**Check B: does the table do what we want?** Run hostile sequences and judge them against the promises. Each row below is one tick: the state during the tick, the inputs during it, and the state captured at the rising edge that ends it.

*Attack: sensor stuck at 1.*

| Tick | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| State | MG | MY | SG | SY | MG | MY |
| C | 1 | 1 | 1 | 1 | 1 | 1 |
| Next | MY | SG | SY | MG | MY | SG |

The main road returns to green at tick 4, three ticks after leaving. P2 holds.

*Attack: reset while the side road is green.*

| Tick | 0 | 1 |
| --- | --- | --- |
| State | SG | MG |
| R | 1 | 0 |
| Next | MG | depends on C |

The side road jumps from green to red with **no yellow**. P1 still holds, but drivers get no warning. We close this newly found gap with a written condition: *reset is used only at power-on or with the road closed*. If that were unacceptable, we would have to change the table.

**P1 for all four states:** main red is $Q_1$ and side red is $Q_1'$. One of them is always 1.

#### Step 6: check the clock

Assume NOT = 20 ps, AND = OR = 40 ps, clock-to-output = 80 ps, setup = 60 ps, hold = 30 ps. Assume $C$ and $R$ change no later than the flip-flop outputs do.

- Longest logic path: $Q_0$ → OR → AND → AND = $40 + 40 + 40 = 120$ ps.
- Minimum period: $80 + 120 + 60 = 260$ ps, about 3.85 GHz.
- Hold: the shortest path, $Q_0$ → AND → $D_1$, gives $80 + 40 = 120$ ps, which exceeds 30 ps. ✓

A 10 s tick is far slower than the limit, so timing is safe.

---

### Faded Example

**Description:** *"Pressing the button sends an unlock pulse to the door."* A **pulse** here means output $Z = 1$ for exactly one clock tick.

Gap decisions already made: one pulse per press, however long the button is held. The button must be released before another press counts. Reset leads to the idle state. Input $B = 1$ means pressed.

States: **I** (idle), **P** (pulsing), **W** (waiting for release).

> [!question] Faded Step 1: fill the four missing cells
>
| State | Next if B = 0 | Next if B = 1 | Z |
| --- | --- | --- | --- |
| I | I | P | 0 |
| P | ? | ? | 1 |
| W | ? | ? | 0 |

> [!check]- Answer & Why
>
| State | Next if B = 0 | Next if B = 1 | Z |
| --- | --- | --- | --- |
| I | I | P | 0 |
| P | I | W | 1 |
| W | I | W | 0 |
>
> P always leaves after one tick, so the pulse cannot stretch. A held button parks the machine in W, which outputs 0. Release from either P or W returns to I.

> [!question] Faded Step 2: minimize the rest  
> Codes: I = 00, P = 01, W = 10. Code 11 is unused, so mark it X (don't-care). With $R = 0$, one result is given: $D_0 = Q_1'Q_0'B$. Find $D_1$ and $Z$, then add reset to $D_1$.

> [!check]- Answer & Why  
> $D_1$ is 1 in cells (01, B=1) and (10, B=1). Each pairs with the neighboring X in row 11:
>
> $$
> D_1 = R' \cdot B \cdot (Q_1 + Q_0)
> $$
>
> $Z$ is 1 in state 01, and pairing it with the X in state 11 gives $Z = Q_0$.
>
> Using X cells makes the gates simpler. It also means those cells now have real values that you have not yet looked at.

> [!question] Faded Step 3: attack the unused code  
> Suppose the flip-flops power up holding 11, before any reset. With $R = 0$, what are the next state and $Z$? Is this acceptable for a door lock? Fix it if not.

> [!check]- Answer & Why  
> $D_1 = B$ and $D_0 = 0$, so the machine reaches W or I in one tick. It recovers. But $Z = Q_0 = 1$ during that tick, so **the door unlocks with no press**.
>
> Use $Z = Q_1'Q_0$, which treats the X as 0. It costs one extra gate input and removes the false pulse.
>
> One more attack: hold $B = 1$ through a reset. After reset the machine is in I, sees $B = 1$, and pulses again. If that is unacceptable, make reset lead to W, so a release is required first.

---

### Boundary Conditions & Failure Modes

**Hand checking works only for small machines.** With $n$ state bits and $m$ input bits, the grid has $2^{n+m}$ cells.

| Machine | State bits + input bits | Cells |
| --- | --- | --- |
| Traffic light with reset | 2 + 2 | 16 |
| Small controller | 4 + 4 | 256 |
| Larger controller | 10 + 8 | 262,144 |

Past a few hundred cells, hand checking stops being realistic. You then need automated checking, or a design split into smaller machines.

**Other limits**

- **Passing traces do not prove correctness.** They show only that the tried sequences met the stated promises. A missing promise hides a bug.
- **Real sensors ignore your clock.** An input that changes near a rising edge can violate setup or hold time. The timing check above assumes inputs are already lined up with the clock, and extra hardware is needed when they are not.
- **One physical event can last many ticks.** A held button or a passing coin looks like many events unless it is first turned into a one-tick pulse.
- **Mealy outputs react within the tick.** Their values depend on present inputs, so test input combinations during a tick as well as the next state.

---

### Exit Check (Unassisted Problem & Transfer)

Work on paper. Finish each part before opening its key.

> [!question] Part A: find the gaps  
> *"A machine sells one drink for ₱15. It takes ₱5 and ₱10 coins. When the customer has paid enough, it drops the drink."*
>
> List every gap you can find and write your decision for each. Then write at least one promise the machine must keep.

> [!check]- Answer & Why  
> Compare your list with this one. Use these decisions for Part B so that your answer can be checked.
>
| Gap | Decision for Part B |
| --- | --- |
| How long does a coin signal last? | $N$ (₱5) and $T$ (₱10) are one-tick pulses |
| Paying ₱20? | Drop the drink ($V = 1$) and return ₱5 ($G = 1$) |
| $N = T = 1$ together? | Fault: keep the current credit, no outputs |
| No coin? | Keep the credit indefinitely |
| Reset? | Credit becomes ₱0, $V = G = 0$, no refund (service use only) |
| Coin right after a sale? | Accepted as the start of a new sale |
| Unused state code? | Go to ₱0 with no outputs |
>
> **Promise:** without faults or resets, money inserted = 15 × drinks + 5 × change coins + credit held. This catches both lost money and free drinks.

> [!question] Part B: build the vending controller  
> Use a **Mealy** machine with states S0, S5, S10 (credit held), coded 00, 01, 10.
>
> 1. Write the state table, including $V$ and $G$.
> 2. Minimize $D_1$, $D_0$, $V$, $G$, then handle reset and code 11.
> 3. Sketch the circuit.
> 4. Write four attack sequences. Record the expected result **before** tracing each one.
> 5. Find the minimum clock period for your circuit using 2-input gates: NOT = 20 ps, AND = OR = 40 ps, XNOR = 60 ps, clock-to-output = 80 ps, setup = 60 ps. $N$, $T$, $R$ arrive no later than the flip-flop outputs.

> [!check]- Answer & Why  
> **State table.** Each entry is next state, then any output that is 1.
>
| State | NT=00 | NT=01 (₱10) | NT=11 | NT=10 (₱5) |
| --- | --- | --- | --- | --- |
| S0 | S0 | S10 | S0 | S5 |
| S5 | S5 | S0, V | S5 | S10 |
| S10 | S10 | S0, V, G | S10 | S0, V |
>
> **Minimized, with code 11 as don't-care.** Let $H$ = XNOR$(N, T)$, which is 1 when there is no single valid coin.
>
> - $D_1$ core: $Q_1H + Q_0NT' + Q_1'Q_0'N'T$
> - $D_0$ core: $Q_0H + Q_1'Q_0'NT'$
> - $V$ core: $N'T(Q_1 + Q_0) + Q_1NT'$
> - $G$ core: $Q_1N'T$
>
> **Attack code 11 before accepting this.** With no coin, $H = 1$ gives $D_1D_0 = 11$, so the machine is **stuck there**. One ₱5 coin then gives $V = 1$ and moves to S10: a free drink *and* ₱10 of credit.
>
> **Fix.** Define $K = R' \cdot (Q_1Q_0)'$ and AND it with all four cores. Now reset and code 11 both lead to 00 with no outputs. Filling row 11 with zeros in the K-maps is also correct, with larger expressions.
>
> 
>
```mermaid
flowchart LR
    IN["Inputs N, T"] --> NS["Next-state cores"]
    IN --> OC["Output cores"]
    NS --> GD["AND with K"]
    OC --> GV["AND with K"]
    R["Reset R"] --> K["K logic"]
    K --> GD
    K --> GV
    GD -- "D1, D0" --> FF["Two D flip-flops"]
    FF -- "Q1, Q0" --> NS
    FF -- "Q1, Q0" --> OC
    FF -- "Q1, Q0" --> K
    GV --> O["V, G"]
    CLK["Clock"] --> FF
```
>
> **Attack traces** (yours may differ; each should target a distinct risk):
>
| Inputs by tick | Expected | Risk targeted |
| --- | --- | --- |
| ₱10, ₱10 | Second tick: V and G | Overpayment |
| ₱5, both, ₱10 | One drink on tick 3, no change | Fault keeps credit |
| ₱5, ₱5, then R with ₱5 | No drink, back to S0 | Reset beats a coin |
| ₱10, ₱5, ₱10 | Drink on tick 2, then ₱10 credit | Back-to-back sales |
| $N = 1$ for 3 ticks | Circuit sells a drink | Breaks the pulse assumption |
>
> The last trace is not a logic error. It shows that a single ₱5 coin seen for three ticks buys a drink, so a one-pulse stage (like the Faded Example) must sit in front.
>
> **Clock.** The longest path ends at $D_1$. Each product term is ready by 100 ps. Two levels of OR bring the sum to 180 ps, and the final AND with $K$ brings it to 220 ps. ($K$ is ready at 100 ps, so it is not the limit.)
>
> $$
> T_{min} = 80 + 220 + 60 = 360 \text{ ps} \approx 2.78 \text{ GHz}
> $$
>
> A different gate arrangement can give a different, equally valid number. At this speed a real coin would last millions of ticks, which is another reason the pulse stage is required.

> [!question] Part C (transfer): the water tank  
> A pump fills a tank. Sensor $L = 1$ means water is at or above the low mark, and $H = 1$ means at or above the high mark. The description is: *"Start pumping when below low. Stop when at high."*
>
> A colleague uses one state bit $Q$ (1 = pumping) with $D = Q'L' + QH'$. Normal fill-and-drain tests pass. Find a constant input that makes the pump misbehave, state the missing decision, and give corrected logic.

> [!check]- Answer & Why  
> Hold $L = 0$, $H = 1$: "below low, yet at high". Water cannot do this, but a broken sensor can.
>
> From $Q = 0$, $D = 1$. From $Q = 1$, $D = 0$. The pump **switches on and off every tick**.
>
> The missing decision is what to do on contradictory sensors. To prevent overflow, choose pump off:
>
> $$
> D = H' \cdot (L' + Q)
> $$
>
> Check: $H = 1$ always stops the pump. With $H = 0$, low water starts it, and between the marks it keeps its previous state. The trade-off is that a faulty sensor can now let the tank run empty, so the decision belongs in the specification.
>
> The transferable move is to attack input combinations that the physical story says cannot happen.

---

### Retention Anchors

**Decision triggers**

- The description says "when X happens": ask what happens if X stays, vanishes early, or repeats.
- Some inputs "can't happen": decide their behavior anyway.
- You used don't-cares: trace what the finished circuit does in those cells.
- A code is unused: check that it recovers **and** produces no harmful output.

**Invariants**

- Every state and input combination has exactly one next state and defined outputs.
- Promises are written before traces are run.
- Check A asks whether circuit matches table. Check B asks whether table matches intent.
- Minimum period = clock-to-output + longest logic + setup. Check hold separately.

**Error traps**

- "My expected sequence works, so the design is correct." It tests only the path you designed for.
- "The description already covers everything." Fill the grid and count the blanks.
- "Don't-care means it doesn't matter." It means *you* are responsible for whatever the gates do there.
