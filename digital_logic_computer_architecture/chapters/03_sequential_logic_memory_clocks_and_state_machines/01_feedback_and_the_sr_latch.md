## Feedback and the SR Latch

### Advance Organizer

**Where this fits.** So far you have built circuits such as adders, where signals flow one way, from inputs to outputs. Change the inputs and the old answer is gone. Such a circuit is called **combinational**: it has no memory.

A processor also needs to *keep* values. This unit builds the smallest circuit that does: a **latch**, which stores one bit. A circuit whose behaviour depends on something it stored earlier is called **sequential**.

**The anchor.** You press an elevator call button and let go. The light stays on. It goes off only when the car arrives.

| Elevator | Latch word | Meaning |
| --- | --- | --- |
| You press the button | **set** | make the stored bit 1 |
| The car arrives | **reset** | make the stored bit 0 |
| Nothing happens | **hold** | keep whatever is stored |

A **pulse** is an input that goes to 1 briefly and then returns to 0, like your finger on the button.

**Two refreshers.**

- A **NOR** gate outputs 1 only when both of its inputs are 0.
- A **trace table** has one row per step and records the values after that step.

### Entry Prediction

> [!question] Commit before reading on  
> Take two NOR gates. Gate 1 reads input **R** and the output of gate 2. Gate 2 reads input **S** and the output of gate 1. Gate 1's output is called **Q**.
>
> Right now S = 0 and R = 0. A moment ago, S was pulsed to 1. Is Q now 0, 1, or impossible to tell? What if R had been pulsed instead?

> [!check]- Answer & Why  
> After an S pulse, Q = 1. After an R pulse, Q = 0. The inputs right now are identical (0, 0), but the outputs differ, because the circuit kept a record of which pulse came last.

### Intuition to Formalism

#### The wiring

```mermaid
flowchart LR
    R["R (reset input)"] --> G1["Gate 1: NOR"]
    S["S (set input)"] --> G2["Gate 2: NOR"]
    G1 --> Q["Q (stored bit)"]
    G2 --> P["Q̄ (partner output)"]
    Q -- "fed back" --> G2
    P -- "fed back" --> G1
```

$$
Q = \overline{R + \overline{Q}} \qquad \overline{Q} = \overline{S + Q}
$$

A **feedback loop** is a wire path that leads from a gate's output, possibly through other gates, back to that same gate's input. Here gate 1 feeds gate 2, and gate 2 feeds gate 1. This pair is called **cross-coupled**.

The second output is written $\overline{Q}$ ("not Q") because in normal use it is the opposite of Q. Keep an eye on that promise; one input combination breaks it.

#### Two shortcuts for tracing NOR

1. **A 1 wins.** If either input is 1, the output is 0.
2. **A 0 steps aside.** If one input is 0, the output is NOT of the other input.

Because of the loop, you cannot trace left to right once, since each gate needs the other's answer. Instead, start from the **old** output values, apply the new inputs, and recompute one gate at a time until nothing changes. The circuit has then **settled**.

#### Worked example: a set pulse

Start with Q = 0 and $\overline{Q}$ = 1, both inputs 0.

| Step | S | R | Q | $\overline{Q}$ | What happened and why |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 1 | Resting |
| 1 | 1 | 0 | 0 | 1 | S rises; gates have not reacted yet |
| 2 | 1 | 0 | 0 | **0** | Gate 2 sees S = 1, and a 1 wins |
| 3 | 1 | 0 | **1** | 0 | Gate 1 now sees two 0s |
| 4 | 1 | 0 | 1 | 0 | Gate 2 rechecked: no change, settled |
| 5 | **0** | 0 | 1 | 0 | S falls, and **nothing else changes** |

Step 5 is the key. Gate 2 still sees a 1, now coming from Q instead of from S. **Q has taken over S's job.** That is why the pulse can end.

The pulse must last long enough for the change to get through both gates (their propagation delays). Every trace in this unit assumes it does.

#### Faded example: a reset pulse

> [!question] Fill in the blanks  
> Continue from Q = 1, $\overline{Q}$ = 0.
>
| Step | S | R | Q | $\overline{Q}$ | Reason |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 1 | 0 | Resting |
| 1 | 0 | 1 | 1 | 0 | R rises |
| 2 | 0 | 1 | **0** | 0 | Gate 1 sees R = 1 |
| 3 | 0 | 1 | ? | ? | Which gate reacts, and why? |
| 4 | 0 | 0 | ? | ? | R falls |

> [!check]- Answer & Why  
> Step 3: Q = 0, $\overline{Q}$ = **1**. Gate 2 now sees S = 0 and Q = 0, so it outputs 1.
>
> Step 4: Q = **0**, $\overline{Q}$ = **1**. Gate 1 still sees a 1, now from $\overline{Q}$ instead of from R. The partner output has taken over R's job.

#### The same story over time

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 215" width="100%" role="img" aria-label="(svg_diagram) Timing of S, R and Q">  
<title>(svg_diagram) Timing of S, R and Q</title>  
<g fill="currentColor" font-size="14" font-family="sans-serif">  
<text x="10" y="18">(svg_diagram) Time runs left to right</text>  
<text x="10" y="65">S</text>  
<text x="10" y="115">R</text>  
<text x="10" y="165">Q</text>  
<text x="55" y="200">hold 0</text>  
<text x="132" y="200">set</text>  
<text x="225" y="200">hold 1</text>  
<text x="328" y="200">reset</text>  
<text x="420" y="200">hold 0</text>  
</g>  
<g stroke="currentColor" fill="none" stroke-width="2">  
<path d="M40 70 H120 V45 H170 V70 H500" />  
<path d="M40 120 H320 V95 H370 V120 H500" />  
<path d="M40 170 H130 V145 H328 V170 H500" />  
</g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="3 4" opacity="0.5">  
<path d="M120 35 V180" />  
<path d="M320 35 V180" />  
</g>  
</svg>

Q changes slightly **after** the input does, because gates take time. It then stays put after the input goes away.

#### The rule

| S | R | Q afterwards | Name |
| --- | --- | --- | --- |
| 0 | 0 | unchanged | **hold** |
| 1 | 0 | 1 | **set** |
| 0 | 1 | 0 | **reset** |
| 1 | 1 | 0, and $\overline{Q}$ is 0 too | **forbidden input combination** |

This circuit is the **SR latch**, named for Set and Reset.

### First-Principles Mechanism & Misconceptions

#### Why holding works

With S = R = 0, both zeros step aside, so each gate acts as a NOT. The loop becomes two NOTs in a ring:

| Try (Q, $\overline{Q}$) | Do both gates agree? |
| --- | --- |
| (1, 0) | Yes, it stays |
| (0, 1) | Yes, it stays |
| (0, 0) | No, both gates want to output 1 |
| (1, 1) | No, both gates want to output 0 |

There are exactly **two** self-consistent resting arrangements. Two possibilities is what one bit can record. The inputs choose which one you land in, and the loop keeps you there.

#### Misconception 1: "Outputs depend only on the current inputs"

> [!question] Predict  
> Two identical latches both have S = 0 and R = 0. Must their Q outputs match?

> [!check]- Answer & Why  
> **No.** One may have been set last and the other reset last.
>
> **Refute:** your two traces both ended with inputs (0, 0), one with Q = 1 and one with Q = 0.
>
> **Repair:** "current inputs decide the output" holds for circuits **without** feedback. With this loop, you need the inputs *and* the stored value.

#### Misconception 2: "S = 0 and R = 0 clears the bit"

> [!question] Predict  
> A latch holds Q = 1. Both inputs stay at 0 for a long time. What is Q?

> [!check]- Answer & Why  
> **Q = 1.** Gate 2 reads Q = 1, so $\overline{Q}$ = 0. Gate 1 reads R = 0 and $\overline{Q}$ = 0, so Q = 1.
>
> **Repair:** two zeros mean "no order given", not "store zero". To clear the bit, you need a 1 on R. Taking your finger off the elevator button does not turn off its light.

#### Boundary: S = R = 1

A 1 wins at both gates, so Q = 0 and $\overline{Q}$ = 0. While the inputs are held, this output is perfectly predictable. The trouble is that the two outputs are no longer opposites.

The bigger problem comes on release. Suppose both inputs drop **together** and the two gates are exactly equally fast:

| Moment | S | R | Q | $\overline{Q}$ |
| --- | --- | --- | --- | --- |
| Both held | 1 | 1 | 0 | 0 |
| Both released | 0 | 0 | 0 | 0 |
| One gate delay later | 0 | 0 | 1 | 1 |
| Two gate delays later | 0 | 0 | 0 | 0 |

In this idealized model it flips forever. In real hardware, tiny differences in speed and electrical noise let one gate win, possibly after an unusually long wavering period. **The logic diagram cannot tell you which gate wins.**

"Together" means the second input drops before the effect of the first has travelled around the loop. Nothing inside the latch prevents S = R = 1, so whoever drives the inputs must avoid it.

**Where this table applies:** to the latch built from NOR gates. A NAND-built version exists, but its inputs behave differently, so do not reuse this table for it.

### Contrasting Cases

Compare the latch with a **non-example** that also uses two NOR gates but has no loop: X = NOR(S, R), then Y = NOR(X, 0). This simplifies to Y = S OR R.

| Case | Circuit | History of (S, R) | Final output | Lesson |
| --- | --- | --- | --- | --- |
| A | Latch | (1,0) → (0,0) | Q = 1 | Remembers the set |
| B | Latch | (0,1) → (0,0) | Q = 0 | Same final inputs as A, different result |
| C | Latch | (1,0) → (0,0) → (1,0) → (0,0) | Q = 1 | A second set adds nothing |
| D | No loop | (1,0) → (0,0) | Y = 0 | **Forgets** as soon as the input ends |

Case D is a doorbell, which sounds only while pressed. Cases A to C are the elevator button. The difference is not the gate type or the gate count. It is the feedback.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, explain what keeps Q at 1 after S returns to 0. Name what each gate is reading.

> [!check]- Answer & Why  
> Gate 2 reads Q = 1, which forces $\overline{Q}$ = 0. Gate 1 reads R = 0 and $\overline{Q}$ = 0, so it keeps Q = 1. Each output supports the other, so S is no longer needed.

> [!question] 2. Pulse series  
> Q starts at 0. The (S, R) inputs take these values in order, settling each time:  
> (0,0), (1,0), (0,0), (0,1), (0,0), (0,1), (1,0), (0,0).  
> Write Q after each.

> [!check]- Answer & Why  
> **0, 1, 1, 0, 0, 0, 1, 1.**
>
> Every (0,0) copies the previous Q. The sixth input resets a bit that is already 0, so nothing changes. If any (0,0) gave you an automatic 0, revisit Misconception 2.

> [!question] 3. Discrimination  
> A latch is being held at S = R = 1. Find the final Q for each way of releasing it:  
> (a) S drops first, then R much later.  
> (b) R drops first, then S much later.  
> (c) Both drop together.

> [!check]- Answer & Why  
> (a) **Q = 0.** After S drops, the inputs are (0,1), a reset, which is then held.
>
> (b) **Q = 1.** After R drops, the inputs are (1,0), a set, which is then held.
>
> (c) **Cannot be predicted.** The gates race. In (a) and (b), the input released last decides the result.

> [!question] 4. Novel transfer  
> A door alarm must keep sounding after an intruder closes the door, until a guard turns a key. You have a door signal D (1 = open), a key signal K (1 = turned), and an SR latch whose Q drives the siren.
>
> First, wire the simplest version. Then find what goes wrong if the key is turned while the door is open, and fix it with gates you know.

> [!check]- Answer & Why  
> **Simplest version:** S = D, R = K.
>
> **Flaw:** with the door open and the key turned, S = R = 1, so Q = 0 and the siren goes silent while the door is still open. Releasing both together also leaves the result unpredictable.
>
> **Fix:** S = D, R = K AND (NOT D). The reset now works only when the door is closed. R can be 1 only when D = 0, so S and R are never both 1 once signals have settled.

> [!question] 5. Spiral link: tracing gate networks  
> When you traced XOR, NAND and NOR networks earlier, you computed each gate once, from inputs to output. Why does that fail for the latch, and what do you do instead?

> [!check]- Answer & Why  
> There is no first gate to compute, because each needs the other's output. Instead, begin with the old output values, update one gate at a time, and repeat until nothing changes. The starting value of Q must be given or already written by an earlier pulse.

### Retention Anchors

**Primitives**

- **Feedback loop:** an output finds its way back to its own gate's input.
- **Set, reset, hold:** write 1, write 0, keep.
- **Forbidden input combination:** S = R = 1.

**Causal edges**

- S = 1 → $\overline{Q}$ = 0 → Q = 1 → Q keeps $\overline{Q}$ at 0, even after S ends.
- R = 1 → Q = 0 → $\overline{Q}$ = 1 → $\overline{Q}$ keeps Q at 0, even after R ends.
- S = R = 1 → both outputs 0 → releasing together starts a race.

**Refuted**

- ~~Outputs depend only on current inputs.~~ With feedback, history matters.
- ~~S = R = 0 clears the bit.~~ It holds the bit.

**Coming next:** how to control *when* a latch is allowed to change.
