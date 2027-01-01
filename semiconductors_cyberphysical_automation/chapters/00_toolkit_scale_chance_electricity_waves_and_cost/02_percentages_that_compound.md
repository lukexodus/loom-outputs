## Percentages that compound

### Advance Organizer

**Goal:** find the true result of several percentage changes in a row, and spot claims that add percentages when they should multiply.

**You need:** basic arithmetic with decimals and a calculator. For example, 30% of 70 is $0.30 \times 70 = 21$.

**Use this when** changes happen one after another, and each acts on **what the previous change left behind**. Changes like this are said to **compound**. A roadmap promising repeated shrinks, a product passing through several factory stages, and an automation pitch stacking time savings can all work this way.

All numbers in this unit are invented for practice. They are not data from any company.

> [!question] Entry Prediction
>
> 1. A block of circuitry takes up 100 units of space. A redesign makes it 30% smaller. A second redesign makes it 30% smaller again. How much space does it take now?
> 2. A factory line's hourly output drops 50% after a rushed automation install. A later fix raises output by 50%. Is the line back to normal?

> [!check]- Answer & Why
>
> 1. **49 units, not 40.** The first cut removes 30 of 100, leaving 70. The second removes 30% of **70**, which is only 21.
> 2. **No. It is at 75% of normal.** The drop takes 100 to 50. The rise adds 50% of **50**, which is 25.
>
> In both cases, the second percentage is taken from a different starting amount than the first.

### Conceptual Why + Worked Example

#### Every percent change is a multiplier

A **ratio** compares two amounts by division. Here we divide the new amount by the old one. If space goes from 100 to 70, the ratio is $70 \div 100 = 0.70$. We call this multiplying number the **factor**.

**Percent change** says how far the factor is from 1:

$$
\text{percent change} = \frac{\text{new} - \text{old}}{\text{old}} \times 100\% = (\text{factor} - 1) \times 100\%
$$

| Claim | Factor | Meaning |
| --- | --- | --- |
| 30% smaller | 0.70 | 70% is left |
| 10% more | 1.10 | the original plus a tenth |
| 50% drop | 0.50 | half is left |
| 100% rise | 2.00 | doubled |

Why multiply? "30% smaller" means "keep 70% **of whatever is there now**". To do that twice, you apply 0.70 to the start, then apply 0.70 to that result:

$$
100 \times 0.70 \times 0.70 = 49
$$

#### See the second cut get smaller

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 215" width="100%" role="img" aria-label="Three bars of length 100, 70 and 49. The first cut removes 30 and the second removes 21.">  
<title>Two successive 30% shrinks (svg_diagram)</title>  
<text x="90" y="18" font-size="13" fill="currentColor">Two successive 30% shrinks (svg_diagram)</text>  
<text x="8" y="53" font-size="13" fill="currentColor">Start</text>  
<rect x="90" y="34" width="400" height="28" fill="`#2f6fb0`" />  
<text x="290" y="53" font-size="13" text-anchor="middle" fill="`#ffffff`">100</text>  
<text x="8" y="103" font-size="13" fill="currentColor">Shrink 1</text>  
<rect x="90" y="84" width="280" height="28" fill="`#2f6fb0`" />  
<text x="230" y="103" font-size="13" text-anchor="middle" fill="`#ffffff`">70 left</text>  
<rect x="370" y="84" width="120" height="28" fill="none" stroke="`#c0504d`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="430" y="103" font-size="12" text-anchor="middle" fill="currentColor">cut 30</text>  
<text x="8" y="153" font-size="13" fill="currentColor">Shrink 2</text>  
<rect x="90" y="134" width="196" height="28" fill="`#2f6fb0`" />  
<text x="188" y="153" font-size="13" text-anchor="middle" fill="`#ffffff`">49 left</text>  
<rect x="286" y="134" width="84" height="28" fill="none" stroke="`#c0504d`" stroke-width="2" stroke-dasharray="5 4" />  
<text x="328" y="153" font-size="12" text-anchor="middle" fill="currentColor">cut 21</text>  
<text x="90" y="195" font-size="13" fill="currentColor">Each cut is 30% of what is left, not 30% of the start.</text>  
</svg>

#### Worked example 1: a batch through three stages

A factory starts 1,000 chips. **Yield** means the share of parts that come out of a stage still working.

| Stage | Yield |
| --- | --- |
| Printing the circuit shapes | 90% |
| Cutting the chips apart | 95% |
| Packaging (sealing each chip in a protective case with connectors) | 80% |

```mermaid
flowchart LR
    A["1,000 started"] -->|"printing × 0.90"| B["900 working"]
    B -->|"cutting × 0.95"| C["855 working"]
    C -->|"packaging × 0.80"| D["684 working"]
```

**Step 1: name the quantity.** We are tracking the number of working chips. *Why: every factor must act on this same quantity.*

**Step 2: turn each yield into a factor.** 0.90, 0.95 and 0.80. *Why: a yield is already the share kept.*

**Step 3: multiply in order.** $1000 \times 0.90 = 900$, then $900 \times 0.95 = 855$, then $855 \times 0.80 = 684$. *Why: a stage can only work on parts that reached it.*

**Step 4: report the net change.** The combined factor is $0.90 \times 0.95 \times 0.80 = 0.684$, so the change is $(0.684 - 1) \times 100\% = -31.6\%$.

**Step 5: compare with the shortcut.** Adding the losses gives $10 + 5 + 20 = 35\%$, or 650 survivors. That is wrong by 34 chips, because it charges every stage's loss against all 1,000.

The general pattern is:

$$
\text{final} = \text{start} \times f_1 \times f_2 \times f_3 \times \dots
$$

Here each $f$ is one stage's factor.

#### Worked example 2: the same factor again and again

A **chiplet** is a small chip that is combined with other small chips inside one package. Suppose attaching each chiplet leaves 98% of the packages working. How does a 4-chiplet design compare with an 8-chiplet design at this step of manufacturing?

Four attachments give:

$$
0.98 \times 0.98 \times 0.98 \times 0.98 = 0.98^4 \approx 0.922
$$

The small raised 4 is an **exponent**. It counts how many times the factor is used in the multiplication. You already use this with $10^3 = 10 \times 10 \times 10$. Note that $0.98^4$ does **not** mean $0.98 \times 4$. On a calculator, use the $x^y$ key.

| Attachments | Calculation | Packages still working | Shortcut: subtract 2% each time |
| --- | --- | --- | --- |
| 4 | $0.98^4$ | 92.2% | 92% |
| 8 | $0.98^8$ | 85.1% | 84% |
| 30 | $0.98^{30}$ | 54.5% | 40% |
| 60 | $0.98^{60}$ | 29.8% | −20% (impossible) |

The shortcut looks harmless for a few steps and fails badly for many.

**The trade-off:** going from 4 to 8 attachments lowers the surviving share from 92.2% to 85.1%. A chiplet design may offer other benefits, but they have to be worth this assembly loss.

#### Worked example 3: undoing a drop

An automated station replaces a manual one. Output falls from 200 to 100 units per hour because the machine jams on bent parts that workers used to straighten.

**What factor gets back to 200?** Call it $u$. We need $100 \times u = 200$, so $u = 2$. That is a **100% rise**.

In general, a change with factor $f$ is undone by the factor $1 \div f$, because $f \times (1 \div f) = 1$.

A promise to "recover 50%" would reach only 150. This arithmetic does not say whether automation or people are better. It says to compare **actual output**. Putting a person back to handle bent parts could beat adding more machinery, and only measurement of both setups can settle it.

### Faded Example

> [!question] Fill the blanks  
> Inspecting one circuit board takes 60 seconds. Upgrade A cuts the time by 25%. Upgrade B then cuts the **remaining** time by 20%. A new safety check then raises the time by 10%.
>
> 1. Factor for A: $1 - 0.25 = 0.75$
> 2. Factor for B: ______
> 3. Factor for the safety check: ______
> 4. Combined factor: ______
> 5. Final time: ______ seconds
> 6. Net percent change: ______
> 7. From the final time, what percent rise would bring it back to 60 seconds? ______

> [!check]- Answer & Why  
> 2. **0.80**, because 80% of the time remains.  
> 3. **1.10**, because the time grows, so the factor is above 1.  
> 4. $0.75 \times 0.80 \times 1.10 = \mathbf{0.66}$  
> 5. $60 \times 0.66 = \mathbf{39.6}$ seconds  
> 6. $(0.66 - 1) \times 100\% = \mathbf{-34\%}$. Adding $-25 - 20 + 10$ would wrongly give $-35\%$.  
> 7. $1 \div 0.66 \approx 1.515$, so a **51.5% rise**. It is larger than 34% because it is measured from the smaller number, 39.6.

### Boundary Conditions & Failure Modes

#### The change covers only part of the job

A job takes 100 minutes, of which 30 are printing. Cutting **printing** time by 50% saves 15 minutes. The job takes 85 minutes, so its factor is 0.85, not 0.50. Apply a factor only to the amount it actually describes.

#### A later percentage no longer holds

Upgrade B's "20% saving" may have been measured **without** Upgrade A. If both remove the same wasted motion, B will save less after A. Multiplication is only as good as the factors you feed it.

This also applies to a **digital twin**, a computer model meant to mimic a real machine or factory. Suppose the model assumes each of 10 stages keeps 99%, but the real stages keep 95%:

- Model: $0.99^{10} \approx 90.4\%$
- Real line: $0.95^{10} \approx 59.9\%$

The computer multiplies correctly and is still wrong by about 30 percentage points. The fix is to measure the stages and correct the model.

#### "50% faster" is not "50% less time"

"50% faster" means 1.5 times as much work per minute. Each job therefore takes $1 \div 1.5 \approx 0.667$ of the old time, which is about **33% less time**.

#### Percent is not percentage points

If yield goes from 80% to 90%, it rose by 10 **percentage points** (90 minus 80). As a percent change it rose by $(0.90 \div 0.80 - 1) \times 100\% = 12.5\%$. Ask which one a claim means.

#### Chip labels are not ruler measurements

It is tempting to read a move from "5 nm" to "3 nm" as every side shrinking by a factor of 0.6. Today's labels are names for manufacturing generations, **not measured side lengths**. You cannot calculate area from them. The label alone also does not tell you how much faster or cheaper a chip is. Ask for measured area, speed and cost.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem  
> A factory starts 2,000 modules. Each passes through 6 assembly stages, and each stage keeps 95% of what enters.
>
> a) How many modules are still working at the end, and what percent were lost?  
> b) Separately, a factory's daily output of good modules fell 20%. What percent rise restores it?

> [!check]- Answer & Why  
> a) $2000 \times 0.95^6 \approx 2000 \times 0.735 \approx \mathbf{1{,}470}$ modules. The loss is about **26.5%**. Adding six 5% losses would give 30% and 1,400 modules, but later stages take their 5% from fewer modules.
>
> b) The factor was 0.80, so the undoing factor is $1 \div 0.80 = 1.25$. Output must rise **25%**, because the rise is measured from the lower level.

> [!question] Transfer: judge a roadmap claim  
> A slide says: "Each of our next two generations shrinks the side length of a square memory block by 20%, so the block's area falls 40% overall." Is this right? Does the slide show the block will be cheaper?

> [!check]- Answer & Why  
> **The area claim is wrong.** Each generation multiplies the side length by 0.80. Area scales with the square of side length, so each generation multiplies area by $0.80^2 = 0.64$. Over two generations:
>
> $$
> 0.64^2 = 0.4096
> $$
>
> About 41% of the area remains, so it falls about **59%**. The slide added the two side shrinks and treated the total as an area change.
>
> **It does not show the block will be cheaper.** A smaller area says nothing by itself about the expense of making it or the share that will work. Those need their own evidence.

### Retention Anchors

**Decision triggers**

- "Then", "again", "per stage" or "per generation": check whether the factors should be multiplied.
- The same factor repeated $n$ times: write $f^n$.
- "Recover" or "get back to": use $1 \div f$.

**Invariants**

- A percentage always has a base. Ask "percent **of what**?"
- final = start × all the factors, when each factor applies to the result before it.
- A side factor of $f$ on a square gives an area factor of $f^2$.

**Common error traps**

| Trap | Correction |
| --- | --- |
| Two 30% shrinks leave 40% | They leave $0.7^2 = 49\%$ |
| A 50% rise undoes a 50% drop | It reaches 75%; you need a 100% rise |
| $0.98^8$ means $0.98 \times 8$ | It means eight copies of 0.98 multiplied |
| Correct arithmetic proves the claim | The factors must also match reality |
