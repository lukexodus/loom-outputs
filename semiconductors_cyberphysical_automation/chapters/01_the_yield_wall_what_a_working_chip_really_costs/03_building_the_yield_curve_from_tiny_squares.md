## Building the yield curve from tiny squares

### Advance Organizer

**Where you are.** You know that a wafer is cut into many dies (individual chips), that a killer defect (a flaw that stops a die from working) ruins the die it lands on, and that larger dies are bigger targets.

**The open problem.** *How much* worse off is a bigger die? If you double its area, do you lose twice as many chips? By the end of this unit you can calculate the answer for a die size you have never seen.

**Two refreshers:**

- **Percentages compound.** Keeping 90% and then 90% of what is left gives $0.9 \times 0.9 = 0.81$.
- **Independent chances multiply.** If two things don't affect each other, the chance that both happen is one chance times the other.

> [!question] Entry Prediction  
> A factory makes a chip with a 1 cm² die, and 80% of the dies work. It then makes a 4 cm² die on the same line, with defects just as frequent. About what percentage will work?
>
> **A.** 20% (lose 20 points for each cm²)  
> **B.** 41%  
> **C.** 80% (same factory, same success rate)
>
> Commit to one, and say why, before opening the answer.

> [!check]- Answer & Why  
> **B, about 41%.** Picture the large die as four 1 cm² patches. The die works only if all four are free of killer defects. Each patch is clean with chance 0.8, and if the patches don't affect each other:
>
> $$
> 0.8 \times 0.8 \times 0.8 \times 0.8 = 0.41
> $$
>
> **A** subtracts the same number of points each time, but each new patch can only ruin dies that are *still alive*. **C** ignores that the larger die gives defects four times as much room to hit.

### Concrete-to-Abstract Model

#### Concrete: 100 dies and 100 defects

Take 100 dies, each 2 cm². On this line there is, on average, 0.5 killer defect on every square centimetre.

- **Defect density, $D$,** is the average number of killer defects per unit of area. Here $D = 0.5$ per cm².
- **Die yield, $Y$,** is the fraction of dies that work.

The 100 dies cover 200 cm², so they collect about $200 \times 0.5 = 100$ killer defects. That is an average of **one per die**.

Does every die therefore die? No. Defects don't take turns. Some dies get two or three, which leaves others with none. The dies with none are your working chips.

In general, the average number of killer defects per die is $A \times D$, where $A$ is die area. Here it is $2 \times 0.5 = 1$.

#### Representational: cut one die into tiny squares

Cut a die into $n$ equal squares. It works only if **every** square is clean.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 235" width="100%" role="img" font-family="sans-serif" font-size="13" fill="currentColor">  
<title>One die cut into 1, 4 and 100 squares (svg_diagram)</title>  
<text x="95" y="24" text-anchor="middle">1 square</text>  
<text x="330" y="24" text-anchor="middle">4 squares</text>  
<text x="565" y="24" text-anchor="middle">100 squares</text>  
<rect x="20" y="40" width="150" height="150" fill="`#d9534f`" fill-opacity="0.3" />  
<rect x="330" y="40" width="75" height="75" fill="`#d9534f`" fill-opacity="0.3" />  
<rect x="580" y="85" width="15" height="15" fill="`#d9534f`" fill-opacity="0.5" />  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="20" y="40" width="150" height="150" />  
<rect x="255" y="40" width="150" height="150" />  
<rect x="490" y="40" width="150" height="150" />  
<path d="M330 40V190M255 115H405" />  
<path stroke-width="0.6" d="M505 40V190M520 40V190M535 40V190M550 40V190M565 40V190M580 40V190M595 40V190M610 40V190M625 40V190M490 55H640M490 70H640M490 85H640M490 100H640M490 115H640M490 130H640M490 145H640M490 160H640M490 175H640" />  
</g>  
<circle cx="117" cy="92" r="4" fill="`#d9534f`" />  
<circle cx="352" cy="92" r="4" fill="`#d9534f`" />  
<circle cx="587" cy="92" r="4" fill="`#d9534f`" />  
<text x="95" y="212" text-anchor="middle">average 1 per square</text>  
<text x="330" y="212" text-anchor="middle">average 0.25 per square</text>  
<text x="565" y="212" text-anchor="middle">average 0.01 per square</text>  
</svg>

*(svg_diagram) The same die with one sample defect (red dot). The die is dead in all three views. Finer squares only pin down more precisely where the damage is.*

Why make the squares tiny? Because an *average count* and a *chance* are different things. A 2 cm² die averages one defect, but that does not make it 100% certain to be hit.

In a very small square, two defects almost never land together. So if a square averages 0.001 defect, about 1 such square in 1,000 is hit, and its chance of being hit is very nearly 0.001.

That gives a recipe:

1. Each square averages $\dfrac{A \times D}{n}$ defects.
2. So each square is clean with chance about $1 - \dfrac{A \times D}{n}$.
3. Assume each square's fate is independent of the others. Multiply all $n$ chances:

$$
Y \approx \left(1 - \frac{A \times D}{n}\right)^{n}
$$

For our die, $A \times D = 1$:

| Squares $n$ | Calculation | Estimated yield |
| --- | --- | --- |
| 1 | $(1-1)^1$ | 0% (average wrongly read as certainty) |
| 2 | $0.5^2$ | 25.0% |
| 4 | $0.75^4$ | 31.6% |
| 10 | $0.9^{10}$ | 34.9% |
| 100 | $0.99^{100}$ | 36.6% |
| 1,000 | $0.999^{1000}$ | 36.8% |

The answers settle down. About **37 of the 100 dies** in our concrete case should work.

#### Abstract: the number $e$

The value the table approaches is $1/e \approx 0.368$. Here $e \approx 2.718$ is a fixed number that shows up when you compound a very large number of very small changes. It is a constant, like $\pi$.

The same thing happens for any average. With $A \times D = 2$, a thousand squares give $0.998^{1000} \approx 0.135$, and $e^{-2} \approx 0.135$. So:

$$
\boxed{Y = e^{-A \times D}}
$$

The minus sign means "one divided by": $e^{-2} = 1/e^{2}$. On a scientific calculator, work out $A \times D$, make it negative, and press the $e^x$ key.

```mermaid
flowchart TD
    D["Defect density D<br/>killer defects per cm²"] --> M["A × D<br/>average killer defects per die"]
    A["Die area A in cm²"] --> M
    M --> S["Cut the die into n tiny squares<br/>each clean with chance 1 − AD/n"]
    S --> P["Die works only if all are clean<br/>multiply n chances"]
    P --> Y["Let n grow very large<br/>Y = e^(−A×D)"]
```

#### Reading the curve

Keep $D = 0.5$ per cm² and change only the area:

| Die area | Yield | Points lost in this step | Multiplier from previous row |
| --- | --- | --- | --- |
| 0 cm² | 100% |  |  |
| 1 cm² | 60.7% | 39.3 | × 0.607 |
| 2 cm² | 36.8% | 23.9 | × 0.607 |
| 3 cm² | 22.3% | 14.5 | × 0.607 |
| 4 cm² | 13.5% | 8.8 | × 0.607 |

**The invariant (what stays the same):** at a fixed $D$, each added square centimetre *multiplies* yield by the same factor. The points lost shrink, so the curve is steep at first and then flattens. On a logarithmic yield axis, where equal multiplications are equal steps, it becomes a straight line.

### Worked -> Faded Practice + Misconception Repair

#### Worked example

**Problem.** Inspectors find 1,000 killer defects across 5,000 cm² of wafer. A new die measures 15 mm × 20 mm, and 200 whole dies fit on each wafer. How many should work?

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find $D$ | $1000 \div 5000 = 0.2$ per cm² | Counting over a large area gives a steadier average than one small spot. |
| 2. Find $A$ in cm² | $1.5 \text{ cm} \times 2.0 \text{ cm} = 3 \text{ cm}^2$ | The area unit must match the unit in $D$. |
| 3. Average defects per die | $A \times D = 3 \times 0.2 = 0.6$ | This single number sets the yield. |
| 4. Yield | $e^{-0.6} \approx 0.549$ | This is the chance that every tiny square is clean. |
| 5. Working dies | $200 \times 0.549 \approx 110$ | Yield is a fraction of the whole dies on the wafer. |

The 110 is a long-run average. One wafer might give 101 and another 118, while the average over many wafers steadies near 110.

#### Your turn (faded)

> [!question] Fill in the blanks  
> A different line has $D = 0.1$ per cm². Its die is 25 mm × 32 mm, and 64 whole dies fit on a wafer.
>
> 1. Area: $2.5 \text{ cm} \times 3.2 \text{ cm} = 8 \text{ cm}^2$
> 2. Average killer defects per die: ______
> 3. Yield: ______
> 4. Average working dies per wafer: ______

> [!check]- Answer & Why  
> 2. $8 \times 0.1 = 0.8$. Area and density together give the average hits per die.  
> 3. $e^{-0.8} \approx 0.449$, or 44.9%. The average of 0.8 is **not** an 80% chance of failure, because some dies absorb more than one defect. The failure chance is about 55%.  
> 4. $64 \times 0.449 \approx 29$ dies.
>
> If you got 20%, you calculated $1 - 0.8$. That treats the whole die as a single square, the mistake in the first row of the $n$ table.

#### Misconception repair

**"Yield falls in a straight line as die area grows." False.**

Test it on the curve table. Going from 1 to 2 cm² loses 23.9 points. Extend that straight line to 4 cm²:

$$
36.8 - 2 \times 23.9 = -11\%
$$

A negative yield is impossible. The formula gives 13.5%, because every extra slice of area removes a *fraction of the survivors*, not a fixed number of the original dies.

**"A factory has one yield, the same for every chip it makes." False.**

Use one line with $D = 0.5$ per cm² for two products:

| Product | Die area | Yield |
| --- | --- | --- |
| Small chip | 0.5 cm² | $e^{-0.25} \approx 78\%$ |
| Large chip | 6 cm² | $e^{-3} \approx 5\%$ |

$D$ describes the manufacturing line. $Y$ depends on the line **and** the die. A yield figure quoted without a die area tells you very little.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> At a fixed defect density, why does doubling die area *square* the yield fraction instead of halving it? Answer in two or three sentences without quoting the formula.

> [!check]- Answer & Why  
> A die of double size is like two original-sized halves, and **both** must be clean. If each half is clean with chance $Y$, and the halves are independent, both are clean with chance $Y \times Y = Y^2$. For example, 60% becomes 36%, not 30%.
>
> A complete answer includes the "both halves must survive" condition and the multiplication of independent chances.

> [!question] 2. Judge a new claim  
> A startup says: "Our 7 mm × 7 mm chip yields 90%. Our next chip is 21 mm × 21 mm, made on the same line, so expect yield close to 90%."
>
> Estimate the new yield and name what is wrong with the reasoning. State one assumption your estimate relies on.

> [!check]- Answer & Why  
> Each side is 3 times longer, so the area is $3^2 = 9$ times larger. Think of nine copies of the small die, all of which must be clean:
>
> $$
> 0.9^9 \approx 0.39
> $$
>
> Expect about **39%**, far below 90%. The claim treats yield as a property of the factory alone, when it also depends on die area.
>
> **Assumptions you could name:** defect density stays the same for the new chip, it is the same everywhere on the wafer, defects land independently, and any one killer defect ruins the whole die.
>
> You did not need to know $D$. The old yield already carried that information.

### Retention Anchors

**Core primitives**

| Idea | Meaning |
| --- | --- |
| $D$ | Average killer defects per unit area |
| $A \times D$ | Average killer defects per die |
| $Y$ | Fraction of dies that work |
| $e \approx 2.718$ | The constant that emerges from compounding many tiny changes |
| $Y = e^{-A \times D}$ | The chance that a die has no killer defect |

**Causal edges**

- Larger $A$ or larger $D$ → more average hits per die → lower $Y$.
- Every tiny square must be clean → chances multiply → yield follows an exponential curve.
- Area multiplied by $k$ at the same $D$ → new yield is $(\text{old yield})^k$.

**Boundary conditions**

- One killer defect is taken to ruin the whole die.
- Defects are assumed to land independently, with the same $D$ across the dies compared.
- The formula covers losses from these killer defects only.
- It predicts an average over many dies, not the exact count on one wafer.
- $A$ and $D$ must use matching area units (100 mm² = 1 cm²).

**Next:** you will use this yield fraction to work out what each sellable chip costs.
