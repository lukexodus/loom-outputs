## When correcting makes things worse

### Advance Organizer

A chip factory (a "fab") repeats the same steps on wafer after wafer, and no two results come out exactly alike. The tempting response is to measure each result and correct the machine. This unit shows when that helps, when it does harm, and what to do instead.

You need two earlier ideas:

- **Fab metrology:** we measure wafers between process steps, often only a sample of them, using instruments ("gauges") that have their own errors.
- **The scalding shower:** when a correction takes effect or is observed late, acting hard on what you see can cause overshoot and oscillation.

The new problem is that correction can backfire **even with no delay at all**.

> [!question] Entry Prediction  
> A machine lays down a thin film with a target thickness of 100 nm. Its results scatter randomly around 100, with no trend and no shift. An engineer proposes: "After every wafer, move the setting by exactly the opposite of the last miss."
>
> Will the scatter (a) shrink, (b) stay the same, or (c) grow? Write down your reason.

> [!check]- Answer & Why  
> **(c) It grows.** The last miss was random, so it says nothing about the next one. Moving the setting does not cancel the next random miss. It adds a second source of error on top of it.

### Concrete-to-Abstract Model

#### A grounded case: eight wafers

The film machine has a random miss on each wafer. The numbers below are made up to keep the arithmetic easy. Both columns face **the same random misses**.

- **Leave it alone:** result = 100 + random miss.
- **Fully correct:** result = 100 + setting shift + random miss. After each wafer, subtract that wafer's miss from the setting shift.

| Wafer | Random miss (nm) | Left alone (nm) | Setting shift (nm) | Fully corrected (nm) |
| --- | --- | --- | --- | --- |
| 1 | +2 | 102 | 0 | 102 |
| 2 | +1 | 101 | −2 | 99 |
| 3 | −1 | 99 | −1 | 98 |
| 4 | +1 | 101 | +1 | 102 |
| 5 | −2 | 98 | −1 | 97 |
| 6 | −1 | 99 | +2 | 101 |
| 7 | −1 | 99 | +1 | 100 |
| 8 | +1 | 101 | +1 | 102 |

To compare spread, square each miss from 100, average the squares, then take the square root. Call the result the **typical miss**.

|  | Sum of squared misses | Average | Typical miss |
| --- | --- | --- | --- |
| Left alone | 14 | 14 ÷ 8 = 1.75 | about 1.32 nm |
| Fully corrected | 27 | 27 ÷ 8 = 3.375 | about 1.84 nm |

The "helpful" correction made the typical miss about 40% larger.

#### Why it happens

Look at wafer 5. Wafer 4 came out 1 nm thick, so the setting was lowered. Wafer 5's own random miss happened to be −2 nm. The two added up to a 3 nm miss.

With full correction, each result's miss equals **this wafer's random miss minus the previous one**. You are now exposed to two random draws instead of one. For independent draws, the average squared misses add, so over a long run the average doubles. The typical miss grows by a factor of $\sqrt{2} \approx 1.41$.

This is **tampering**: adjusting a process in response to random noise, which adds variation. The quality expert W. Edwards Deming used this word and demonstrated the effect by dropping marbles through a funnel onto a target.

Earlier you saw that averaging independent noise **steadies** a result. Tampering does the reverse: it stacks one noise draw onto another.

#### When there is a real change

Leaving things alone is not always right. Suppose a replaced part suddenly pushes every film 4 nm thick. That is a **shift**, and it will persist until something corrects it.

You can correct just a fraction of each miss. That fraction is the **gain**. With the random noise removed so you can see the recovery:

| Gain | Miss on successive wafers after the shift (nm) | Spread on pure noise (typical miss, compared with leaving alone) |
| --- | --- | --- |
| 0 (leave alone) | 4, 4, 4, 4 | ×1.00 |
| 0.2 | 4, 3.2, 2.56, 2.05 | ×1.05 |
| 0.5 | 4, 2, 1, 0.5 | ×1.15 |
| 1 (full) | 4, 0, 0, 0 | ×1.41 |

The last column is a standard result for independent noise with no delay: the average squared miss is multiplied by $2/(2-\text{gain})$.

A small gain chases noise less but recovers more slowly. It is the same bargain as with a moving average: smoothing costs time.

#### Two places to measure

So far you measured the **result** and reacted. That is feedback. If you can measure a cause **before** it affects the result, you can adjust in advance. That is **feedforward**.

```mermaid
flowchart LR
    IN["Incoming wafer"] --> PRE["Measure BEFORE the step"]
    PRE --> P["Process step"]
    P --> POST["Measure AFTER the step"]
    PRE -. "feedforward: set this wafer's recipe" .-> P
    POST -. "feedback: nudge a later recipe" .-> P
```

Think of hearing a toilet flush and turning the shower knob before the water turns hot. The mapping is: flush = incoming disturbance, knob = machine setting. The analogy breaks in one way: in a fab you must also know **how much** to turn, as a number.

**The invariant:** act only on information that says something about what will happen next.

### Worked → Faded Practice + Misconception Repair

#### Worked example: feedforward plus batch-to-batch adjustment

A polishing step grinds down a film until it is flat and thin enough. The target thickness left behind is 100 nm. A **recipe** is the list of machine settings; here the setting that matters is polishing time.

**Batch-to-batch recipe adjustment** (also called run-to-run control) means updating the recipe between batches of wafers, using measurements from earlier batches.

**Step 1: Feedforward.** The incoming film measures 164 nm, and the assumed removal rate is 2 nm per second.

$$
\text{time} = \frac{\text{incoming} - \text{target}}{\text{rate}} = \frac{164 - 100}{2} = 32 \text{ s}
$$

*Why:* incoming thickness varies and can be seen before polishing, so each batch gets its own time.

**Step 2: Check the result.** The batch averages 106.4 nm, which is 6.4 nm too thick.

*Why:* feedforward never looks at the output, so only this later measurement can reveal that its assumption was off.

**Step 3: Find the rate that actually occurred.**

$$
\frac{164 - 106.4}{32} = 1.8 \text{ nm/s}
$$

*Why:* the polishing pad has worn, so it removes material more slowly.

**Step 4: Update only halfway (gain 0.5).**

$$
\text{new rate} = 2 + 0.5 \times (1.8 - 2) = 1.9 \text{ nm/s}
$$

*Why:* one batch average still contains some noise. A half step follows a real change without swallowing all of that noise.

**Step 5: Feedforward again.** The next batch arrives at 157 nm, so time = 57 ÷ 1.9 = 30 s. At the true rate of 1.8, it ends at 157 − 54 = **103 nm**. The miss has fallen from 6.4 to 3 nm.

> [!question] Faded step 1: do the next update  
> The last batch came in at 157 nm, was polished for 30 s and ended at 103 nm. Using gain 0.5, update the rate (currently 1.9). The next batch arrives at 155.5 nm. What time do you set? If the true rate is still 1.8, where does it end?

> [!check]- Answer & Why  
> Observed rate = (157 − 103) ÷ 30 = 1.8 nm/s.  
> New rate = 1.9 + 0.5 × (1.8 − 1.9) = 1.85 nm/s.  
> Time = (155.5 − 100) ÷ 1.85 = 30 s.  
> Result = 155.5 − (1.8 × 30) = **101.5 nm**.
>
> *Why it works:* feedforward handles the incoming thickness, while feedback gradually learns the slow change in the machine. Each covers something the other misses.

> [!question] Faded step 2: half correction on pure noise  
> Return to the eight-wafer table and use gain 0.5. Wafer 1 misses by +2, so the setting shift for wafer 2 is −1. Wafer 2 therefore misses by 0. Find the misses for wafers 3, 4 and 5 (random misses: −1, +1, −2). Is wafer 5 better or worse than with no correction?

> [!check]- Answer & Why
>
| Wafer | Setting shift | Random miss | Total miss |
| --- | --- | --- | --- |
| 3 | −1 (unchanged, since wafer 2 missed by 0) | −1 | −2 |
| 4 | −1 − 0.5 × (−2) = 0 | +1 | +1 |
| 5 | 0 − 0.5 × (+1) = −0.5 | −2 | −2.5 |
>
> Wafer 5 is **worse** than the −2 it would have had alone. Half correction still tampers, only less than full correction. Over all eight wafers the average squared miss is about 2.39, between 1.75 (left alone) and 3.375 (full).

#### Misconception 1: "Correcting every deviation always reduces variation"

The eight-wafer run is a counterexample. Correction removes variation only when a miss **predicts** later misses, as with a shift or a slow drift.

This applies to a person turning a knob as much as to an automated controller. What matters is the rule being followed. Automating a bad rule just applies it more often.

To tell a shift from noise, look for a pattern. If misses are independent and equally likely to be high or low, the chance that six particular wafers in a row all land on one side is:

$$
2 \times \left(\tfrac{1}{2}\right)^6 = \tfrac{1}{32} \approx 3\%
$$

Such a run is a reasonable signal to investigate, though not proof. If you keep watching thousands of wafers, some false alarms will still occur.

#### Misconception 2: "The newest measurement should drive the action, however old or noisy"

**Old:** suppose each result arrives one wafer late, and the 4 nm shift occurs. The newest number you have does not yet reflect your latest adjustment.

| Gain | Miss on wafers 1 to 7 (nm, noise removed) |
| --- | --- |
| 1 | 4, 4, 0, −4, −4, 0, 4 |
| 0.5 | 4, 4, 2, 0, −1, −1, −0.5 |

Full correction keeps counting the same error twice and cycles without settling. Half correction overshoots slightly and then dies away.

**Noisy:** the gauge can be wrong even when the wafer is fine. Acting on that reading moves a good process away from target. Averaging several readings helps with errors that differ between readings. It cannot remove an error they all share.

#### Choosing what to do

```mermaid
flowchart TD
    A["A source of variation"] --> B{"Measurable before it acts, with known effect?"}
    B -- "Yes, and gauge error is smaller than the real variation" --> F["Feedforward"]
    B -- "No" --> C{"Does a miss persist into later results?"}
    C -- "No: looks like random scatter" --> L["Leave the setting alone"]
    C -- "Yes: shift or drift" --> D["Feedback with partial gain; lower it if data are late or noisy"]
```

Apply this to **each source separately**, because one machine can need all three answers. "Leave it alone" means do not move the setting. If the random scatter is too wide, you have to improve the machine or the process itself.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> A machine produces exactly 100 nm every time, but its gauge has a random error of typically 1 nm. A controller fully corrects every reading. What happens to the **actual** films, and why?

> [!check]- Answer & Why  
> The actual films go from no variation to a typical miss of about 1 nm.
>
> The causal chain is: the gauge errs → the controller treats the error as real → it moves the setting by the opposite amount → the next film is made wrong by that amount.
>
> The controller has copied the gauge's noise into the product. A smaller gain would copy less of it. With a truly constant process, the right gain is zero.

> [!question] Judge an automation pitch  
> A vendor says: "Our system eliminates variation by correcting 100% of the latest measured error after every wafer." You learn that:
>
> - Results arrive after three more wafers have been processed.
> - Incoming thickness varies by typically 5 nm, and can be measured beforehand with a 1 nm gauge error.
> - The removal rate drifts slowly.
> - There is also random wafer-to-wafer scatter.
>
> What would you challenge, what would you propose, and what evidence would you ask for?

> [!check]- Answer & Why  
> **Challenge:** "Eliminates variation" is unsupported. Fully correcting random scatter is tampering. Full correction on data three wafers old invites overshoot and oscillation, because the same error gets corrected repeatedly before the effect of the first correction is seen.
>
> **Propose, source by source:**
>
> - **Incoming thickness:** use feedforward. The gauge error (1 nm) is much smaller than the real variation (5 nm). If the removal rate is right, this source's effect on the result falls from about 5 nm to about 1 nm.
> - **Rate drift:** use batch-to-batch feedback on an average of several results, with partial gain.
> - **Random scatter:** do not chase it.
>
> **Evidence to request:** a trial in volume production, comparing output spread with the controller on and off, under matching conditions and measured the same way. Ask for the baseline too: beating a badly tampering operator is a much weaker claim than beating a well-run process. A lab demo with instant measurements would not answer the delay problem.

### Retention Anchors

**Core primitives**

- **Tampering:** adjusting in response to random noise, which widens the spread.
- **Feedforward:** measure a cause before it acts and compensate in advance.
- **Batch-to-batch recipe adjustment:** use earlier batches' results to update the recipe for later ones.

**Causal edges**

- Full correction of independent noise → two noise draws per result → average squared miss doubles → typical miss grows about 1.41 times.
- Lower gain → less noise copied into the product → slower recovery from real shifts.
- Late data + high gain → repeated correction of the same error → oscillation.
- Noisy gauge + aggressive action → gauge noise becomes product variation.

**Boundary conditions**

- "Leave it alone" is right for random scatter, and wrong for a persistent shift or drift.
- Feedforward cannot catch what it does not measure, and it inherits errors in its pre-measurement and assumed effect.
- Before trusting any correction rule, ask: **does this measurement tell me something about what comes next?**
