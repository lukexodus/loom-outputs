## Orders of Magnitude, Logarithms, and Concentration Scales

### Advance Organizer

**Position.** This is unit 1 of 53, the first tool in the Chapter 0 toolkit for cell biology and biochemistry.

**Prerequisite refresher.** Scientific notation writes a number as $a \times 10^{n}$ with $1 \le a < 10$ (so $0.000002 = 2 \times 10^{-6}$), and the ratio $B/A$ says how many times as large as $A$ the value $B$ is.

**The problem this solves.** A living cell holds some dissolved substances at amounts thousands of times larger than others. On an ordinary ruler the small ones are squashed into invisibility, so you need a ruler that counts *multiplications*.

| New idea | Question it answers |
| --- | --- |
| Concentration units (M, mM, µM, nM) | How much of a substance is in a given volume? |
| Logarithm | How many tens, or halvings, separate two numbers? |
| Log scale and semi-log axis | How can very small and very large values share one picture? |

> [!question] Entry Prediction  
> Calcium ions are about **1 mM** outside a typical animal cell and about **100 nM** inside it. (mM is a thousandth, and nM a billionth, of the base concentration unit M.)
>
> 1. You draw a 10 cm ruler running from 0 to 1 mM. How far from the left end is the 100 nM mark?
> 2. On a second ruler, every equal step means "ten times more". How many steps separate 100 nM from 1 mM?
> 3. On that second ruler, is the gap from 1 to 10 µM shorter than, longer than, or equal to the gap from 100 to 1000 µM?
>
> Commit to all three answers before opening the key.

> [!check]- Answer & Why
>
> 1. **0.01 mm**, far thinner than a pencil line. 100 nM is one ten-thousandth of 1 mM, and one ten-thousandth of 100 mm is 0.01 mm.
> 2. **4 steps:** 100 nM → 1 µM → 10 µM → 100 µM → 1 mM.
> 3. **Equal.** Each gap is one "times ten", even though the amounts added differ (9 µM against 900 µM).

### Concrete-to-Abstract Model

#### Step 1: Concentration and its units

**Concentration** is the amount of a dissolved substance in each unit of volume. The unit **M** (read "molar") means moles per litre. The prefixes shrink it in steps of 1000.

| Unit | Name | Value in M | Example in a typical animal cell (rounded) |
| --- | --- | --- | --- |
| 1 M | molar | $10^{0}$ | reference unit |
| 1 mM | millimolar | $10^{-3}$ | potassium ion (K⁺) inside: about 140 mM |
| 1 µM | micromolar | $10^{-6}$ |  |
| 1 nM | nanomolar | $10^{-9}$ | free calcium ion (Ca²⁺) inside: about 100 nM |

So $1\ \text{mM} = 1000\ \text{µM}$ and $1\ \text{µM} = 1000\ \text{nM}$.

#### Step 2: A grounded case, the tenfold dilution

Take 1 mL of a 1 mM solution and add 9 mL of water. The same substance now sits in 10 times the volume, so the concentration is 10 times lower. Repeat using the new solution.

| Tube | Concentration | Amount lost from previous tube | Previous ÷ current |
| --- | --- | --- | --- |
| 0 | 1000 µM (= 1 mM) |  |  |
| 1 | 100 µM | 900 µM | 10 |
| 2 | 10 µM | 90 µM | 10 |
| 3 | 1 µM | 9 µM | 10 |

The differences keep changing. The **ratio** stays the same. A ratio between two values is also called the **fold-change**: each step here is a 10-fold decrease.

#### Step 3: The same tubes on two rulers

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 265" width="100%" role="img" aria-label="Same four tubes on two rulers (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Same four tubes on two rulers (svg_diagram)</title>  
<text x="50" y="30" fill="currentColor" font-weight="bold">Ordinary ruler: equal length = equal amount added (svg_diagram)</text>  
<line x1="50" y1="80" x2="590" y2="80" stroke="currentColor" stroke-width="1.5" />  
<path d="M50 74V86 M185 74V86 M320 74V86 M455 74V86 M590 74V86" stroke="currentColor" />  
<g fill="currentColor"><circle cx="50.5" cy="80" r="4" /><circle cx="55.4" cy="80" r="4" /><circle cx="104" cy="80" r="4" /><circle cx="590" cy="80" r="4" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="50" y="62">1, 10</text><text x="110" y="62">100</text><text x="590" y="62">1000 µM</text><text x="50" y="102">0</text><text x="185" y="102">250</text><text x="320" y="102">500</text><text x="455" y="102">750</text><text x="590" y="102">1000</text></g>  
<text x="50" y="145" fill="currentColor" font-weight="bold">Log ruler: equal length = same multiplication</text>  
<line x1="50" y1="190" x2="590" y2="190" stroke="currentColor" stroke-width="1.5" />  
<g fill="currentColor"><circle cx="50" cy="190" r="5" /><circle cx="230" cy="190" r="5" /><circle cx="410" cy="190" r="5" /><circle cx="590" cy="190" r="5" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="50" y="172">1 µM</text><text x="230" y="172">10 µM</text><text x="410" y="172">100 µM</text><text x="590" y="172">1 mM</text><text x="50" y="214">-6</text><text x="230" y="214">-5</text><text x="410" y="214">-4</text><text x="590" y="214">-3</text><text x="140" y="232">× 10</text><text x="320" y="232">× 10</text><text x="500" y="232">× 10</text><text x="320" y="255">lower numbers: power of ten of the value in M</text></g>  
</svg>

The second ruler spaces the tubes evenly because it records only the **exponent** of ten. That exponent has a name.

#### Step 4: The logarithm counts multiplications

Trace this loop, which halves a number until it reaches 1:

```python
n = 1024
steps = 0
while n > 1:
    n = n / 2
    steps = steps + 1
# steps ends at 10
```

It takes 10 halvings because $2^{10} = 1024$. This is why binary search, which discards half the candidates each time, narrows 1024 items to 1 in about 10 halvings.

A **logarithm** is that exponent. The **base** is the number being multiplied repeatedly:

$$
\log_b x = y \quad\text{means}\quad b^{y} = x
$$

- $\log_2 1024 = 10$ (ten doublings from 1, or ten halvings back to 1).
- $\log_{10} 1000 = 3$ (three tens).
- $\log_{10} 1 = 0$ (no multiplications needed).
- $\log_{10} 0.001 = -3$ (three divisions by ten).

A logarithm takes a plain number, so divide a concentration by a reference unit first. Here the reference is 1 M. Writing $[X]$ for "the concentration of X":

$$
[X] = 1\ \text{µM} \;\Rightarrow\; \log_{10}\frac{[X]}{1\ \text{M}} = \log_{10} 10^{-6} = -6
$$

**Two common bases.** $\log_{10}$ counts tens. $\ln$ (the "natural log") uses the base $e \approx 2.718$, and some later formulas are written with it. They differ only by a constant factor:

$$
\ln x \approx 2.3 \times \log_{10} x
$$

The reason is that $10 \approx e^{2.3}$, so every factor of ten is worth 2.3 factors of $e$.

#### Step 5: Products become sums

$100 \times 1000 = 100{,}000$: two tens and three tens make five tens. In general, for positive numbers:

$$
\log(a \times b) = \log a + \log b \qquad \log\frac{a}{b} = \log a - \log b
$$

The second rule gives the **invariant** behind every log scale:

$$
\text{distance from } A \text{ to } B = \log_{10} B - \log_{10} A = \log_{10}\frac{B}{A}
$$

A distance on a log ruler depends only on the ratio. Reversing it, **fold-change $= 10^{\text{distance}}$**.

#### Step 6: Estimating without a calculator

Four anchors cover most needs:

| $a$ | 1 | 2 | 3 | 5 | 10 |
| --- | --- | --- | --- | --- | --- |
| $\log_{10} a$ | 0 | ≈ 0.3 | ≈ 0.5 | ≈ 0.7 | 1 |

You can rebuild them:

- $2^{10} = 1024 \approx 10^{3}$, so ten copies of $\log_{10} 2$ make about 3, giving 0.3.
- $5 = 10/2$, so $\log_{10} 5 \approx 1 - 0.3 = 0.7$.
- $3^2 = 9 \approx 10$, so $\log_{10} 3 \approx 0.5$.

For any concentration, follow this cycle:

```mermaid
flowchart LR
    A["Prefixed value: 5 µM"] -->|"swap prefix for power of ten"| B["In M: 5 × 10^-6"]
    B -->|"product rule"| C["log10 of 5 plus log10 of 10^-6"]
    C -->|"anchor plus exponent"| D["Log value: 0.7 - 6 = -5.3"]
    D -->|"reverse: 10 to the power -5.3"| B
```

Even with no anchors, $a$ lies between 1 and 10, so $\log_{10}(a \times 10^{n})$ lies between $n$ and $n+1$. Guessing $n + 0.5$ is always within half a unit.

#### Step 7: Reading a semi-log axis

A **semi-log plot** has one log axis and one ordinary axis. Below, the horizontal axis just lists three ions. The vertical axis is logarithmic, so each gridline is 10 times the one beneath it.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 315" width="100%" role="img" aria-label="Ion concentrations inside and outside a typical animal cell, semi-log plot (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Ion concentrations inside and outside a typical animal cell, semi-log plot (svg_diagram)</title>  
<text x="110" y="16" fill="currentColor" font-weight="bold">Semi-log plot of ion concentrations (svg_diagram)</text>  
<path d="M110 30H580 M110 60H580 M110 90H580 M110 120H580 M110 150H580 M110 180H580 M110 210H580 M110 240H580 M110 270H580" stroke="currentColor" stroke-opacity="0.2" />  
<line x1="110" y1="30" x2="110" y2="270" stroke="currentColor" />  
<g fill="currentColor" text-anchor="end"><text x="102" y="34">1 M</text><text x="102" y="64">100 mM</text><text x="102" y="94">10 mM</text><text x="102" y="124">1 mM</text><text x="102" y="154">100 µM</text><text x="102" y="184">10 µM</text><text x="102" y="214">1 µM</text><text x="102" y="244">100 nM</text><text x="102" y="274">10 nM</text></g>  
<path d="M210 120V240 M350 55V90 M490 56V99" stroke="currentColor" stroke-width="2" />  
<g fill="currentColor"><circle cx="210" cy="240" r="6" /><circle cx="350" cy="90" r="6" /><circle cx="490" cy="56" r="6" /></g>  
<g fill="none" stroke="currentColor" stroke-width="2"><circle cx="210" cy="120" r="6" /><circle cx="350" cy="55" r="6" /><circle cx="490" cy="99" r="6" /></g>  
<g fill="currentColor"><text x="222" y="244">in: 100 nM</text><text x="222" y="124">out: 1 mM</text><text x="362" y="94">in: 10 mM</text><text x="362" y="55">out: 145 mM</text><text x="502" y="56">in: 140 mM</text><text x="502" y="103">out: 5 mM</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="210" y="292">Ca²⁺</text><text x="350" y="292">Na⁺</text><text x="490" y="292">K⁺</text><text x="345" y="311">filled dot = inside the cell, open dot = outside</text></g>  
</svg>

Positions *between* gridlines are also logarithmic. Going up from one gridline to the next, 2 times sits 30% of the way, 5 times sits 70% of the way, and the halfway point is about 3 times (not 5.5 times).

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: Fold-change for calcium

**Task:** how many fold higher is Ca²⁺ outside than inside?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Same unit | inside $10^{-7}$ M, outside $10^{-3}$ M | A ratio of mismatched units is meaningless |
| 2. Take logs | inside $-7$, outside $-3$ | The exponent is the position on the axis |
| 3. Subtract | $(-3) - (-7) = 4$ | A difference of logs is the log of the ratio |
| 4. Undo the log | $10^{4} = 10{,}000$-fold | The question asks for a ratio, not a distance |
| 5. Check | $1{,}000{,}000\ \text{nM} / 100\ \text{nM} = 10{,}000$ | Direct division agrees |

On the plot, you can get this by counting four gridline gaps between the two Ca²⁺ dots.

#### Worked Example 2: Both directions with a non-round value

**Forward: find the log of 5 µM.**

1. Rewrite it as $5 \times 10^{-6}$ M, so that the units are explicit.
2. Split the product: $\log_{10} 5 + \log_{10} 10^{-6}$.
3. Add: $0.7 + (-6) = -5.3$.
4. Check the range: 5 µM lies between 1 µM ($-6$) and 10 µM ($-5$), so $-5.3$ is plausible. A result of $-6.7$ would mean the 0.7 was subtracted by mistake.

**Reverse: find the concentration whose log is $-4.7$.**

1. Split into a whole number *below* it plus a positive remainder: $-4.7 = -5 + 0.3$.
2. Undo each part: $10^{0.3} \times 10^{-5} \approx 2 \times 10^{-5}$ M.
3. Convert the prefix: **20 µM**.

#### Faded Practice 1: Potassium

> [!question] Complete the missing steps
>
> 1. K⁺ inside is 140 mM $= 1.4 \times 10^{-1}$ M, with log about $-0.85$ (given).
> 2. K⁺ outside is 5 mM $=$ ______ M, with log about ______.
> 3. Distance between the two dots $=$ ______ log units.
> 4. Fold-change $=$ ______, and the higher side is ______.

> [!check]- Answer & Why  
> 2. $5 \times 10^{-3}$ M, so the log is $0.7 - 3 = -2.3$.  
> 3. $(-0.85) - (-2.3) = 1.45$ log units.  
> 4. About **28-fold, higher inside**.
>
> **Why:** $10^{1.45} = 10^{1} \times 10^{0.45}$. The first factor is 10. The second is a little under 3, because $\log_{10} 3 \approx 0.48$. The estimate is therefore just under 30, matching $140/5 = 28$.

#### Faded Practice 2: Run it backwards

> [!question] Which concentration has $\log_{10}([X]/1\ \text{M}) = -7.5$?  
> Give your answer in nM.

> [!check]- Answer & Why  
> About **30 nM**. Write $-7.5 = -8 + 0.5$. Then $10^{0.5} \approx 3$, giving $3 \times 10^{-8}$ M $= 30$ nM. Splitting it as $-7 - 0.5$ is also valid arithmetic, but the positive remainder lets you use the anchor table directly.

#### Misconception 1: "Equal distances mean equal differences"

**Test it.** On the log ruler, 1 → 10 µM and 100 → 1000 µM are the same length. The first adds 9 µM and the second adds 900 µM.

**Repair:** equal distances mean equal **ratios**. To find a difference, convert both positions back to concentrations and then subtract.

#### Misconception 2: "$\log(a+b) = \log a + \log b$"

**Test it.** Let $a = b = 100$. The left side is $\log_{10} 200 \approx 2.3$. The right side is $2 + 2 = 4$, which is the log of $100 \times 100 = 10{,}000$.

**Repair:** only products turn into sums. If you combine amounts, such as 1 µM plus another 1 µM of the same substance in the same volume, **add first** (2 µM) and **then take the log** ($-5.7$).

#### Where the log scale breaks down

- **It hides absolute differences.** Ca²⁺ differs by just under 1 mM across the cell's boundary and Na⁺ by 135 mM. Yet the Ca²⁺ line is about 3.5 times *longer*, because its ratio is far larger.
- **It cannot show zero.** No number of divisions by ten turns a positive value into 0, so $\log 0$ is undefined. A sample containing none of the substance has no position on the axis and must be reported separately. Negative numbers have no position either.
- **Log values depend on the reference unit.** 1 µM is $-6$ relative to 1 M but $+3$ relative to 1 nM. The *distance* between two concentrations is the same with either reference.

### Exit Check (Production & Transfer)

Answer in writing, without a calculator, before opening each key.

> [!question] 1. Explain the cause  
> Why is the gap from 2 to 20 µM exactly as long as the gap from 200 to 2000 µM on a log axis? Why can a "none added" sample (0 µM) not be placed on that axis?

> [!check]- Answer & Why  
> Position on a log axis is the logarithm, so a gap is a difference of logs, which equals the log of the ratio. Both ratios are 10, so both gaps are $\log_{10} 10 = 1$. The amounts added (18 µM and 1800 µM) play no part.
>
> Zero has no position because $10^{y}$ is positive for every $y$. Moving down the axis divides by ten again and again, getting closer to zero without reaching it.

> [!question] 2. Apply it to a new situation  
> A signal causes free Ca²⁺ inside a cell to rise from 100 nM to 800 nM, while the outside stays at 1 mM.
>
> 1. Give $\log_{10}$ (relative to 1 M) before and after.
> 2. What is the fold rise inside, and how far does the dot move on the semi-log plot?
> 3. What is the outside-to-inside ratio after the signal?
> 4. Would this change be visible on a 10 cm ordinary ruler from 0 to 1 mM?

> [!check]- Answer & Why
>
> 1. Before: $-7$. After: $8 \times 10^{-7}$ M gives $0.9 - 7 = -6.1$.
> 2. **8-fold**, so the dot moves **up 0.9 of one gridline gap**. ($\log_{10} 8 = 3 \times \log_{10} 2 \approx 0.9$.)
> 3. $(-3) - (-6.1) = 3.1$ log units, or about **1250-fold**. The gap has narrowed but outside is still far higher.
> 4. **No.** The mark moves from 0.01 mm to 0.08 mm. A large fold-change can be a tiny absolute change (here 700 nM), and each scale shows one of these better than the other.

> [!question] 3. Switch the base  
> You dilute a 1 mM solution by repeated **halving**. About how many halvings bring it to 1 µM? What is $\ln$ of the overall fold-change?

> [!check]- Answer & Why  
> **About 10 halvings**, and $\ln 1000 \approx 6.9$.
>
> The overall change is 1000-fold. Since $2^{10} = 1024$, ten halvings give just under 1 µM, while nine leave about 2 µM. For the natural log, $\ln 1000 \approx 2.3 \times 3 = 6.9$. The same 1000-fold change is 3 tens, about 10 halvings, or 6.9 factors of $e$: one ratio counted in three bases.

### Retention Anchors

**Core primitives**

- M = moles per litre. mM, µM and nM are $10^{-3}$, $10^{-6}$ and $10^{-9}$ M.
- A logarithm is the exponent: it counts the multiplications by the base.
- Anchors: $\log_{10} 2 \approx 0.3$, $\log_{10} 3 \approx 0.5$, $\log_{10} 5 \approx 0.7$.
- $\ln x \approx 2.3 \log_{10} x$.

**Causal edges**

- Multiply concentration by 10 → log rises by 1 → dot moves up one gridline gap.
- Multiply by any factor $k$ → dot moves by $\log_{10} k$, wherever it started.
- Distance $d$ between two dots → fold-change of $10^{d}$.
- Product or ratio of values → sum or difference of logs.

**Boundary conditions**

- Equal spacing means equal ratios, never equal differences.
- $\log(a+b)$ does not split into $\log a + \log b$.
- Zero and negative values cannot appear on a log axis.
- A concentration needs a stated reference unit before you take its log.
