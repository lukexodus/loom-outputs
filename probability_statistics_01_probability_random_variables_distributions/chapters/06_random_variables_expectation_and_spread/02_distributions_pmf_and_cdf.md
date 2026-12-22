## Distributions: PMF and CDF

### Advance Organizer

**Where you are.** This is Unit 31 of 48, in the chapter on random variables. You can already turn an outcome into a number. Now you will record **how much probability each number gets**.

**Two quick refreshers:**

- **Random variable** (ch06.it01): a rule that gives each outcome a number, such as "count the heads".
- **Histogram area** (ch00.it08): when bar areas show proportions, all the areas together equal 1.

**The problem solved here.** Questions such as "exactly 2 heads?", "at most 2?" and "more than 1 but at most 3?" can all be answered from one small table, without listing the outcomes again each time.

> [!question] Entry Prediction  
> Flip a fair coin 3 times and let $X$ be the number of heads. Write down your guesses before reading on.
>
> 1. Are $P(X = 2)$ and $P(X \le 2)$ the same? If not, which is bigger?
> 2. Are $P(1 < X \le 3)$ and $P(1 \le X \le 3)$ the same?

> [!check]- Answer & Why
>
> 1. $P(X=2) = 3/8$, but $P(X \le 2) = 7/8$. "At most 2" also collects the outcomes with 0 heads and 1 head.
> 2. They differ: $4/8$ against $7/8$. The second range includes $X = 1$, which carries probability $3/8$.
>
> If you guessed "same" for either one, watch what happens **at the endpoint** in the sections below.

### Concrete-to-Abstract Model

#### Step 1: Count the outcomes

**Assumptions:** the coin is fair and the flips are independent. Each 3-flip sequence therefore has probability $\tfrac12 \times \tfrac12 \times \tfrac12 = \tfrac18$.

Group the 8 outcomes by the number that $X$ gives them:

| Value $x$ | Outcomes in the event $\{X = x\}$ | Probability |
| --- | --- | --- |
| 0 | TTT | 1/8 |
| 1 | HTT, THT, TTH | 3/8 |
| 2 | HHT, HTH, THH | 3/8 |
| 3 | HHH | 1/8 |

#### Step 2: Check the count by simulation

This reuses the trial function, tally and seed from ch00.it07. One trial is 3 flips, and it returns the number of heads.

```python
import random

random.seed(31)
RUNS = 8000

def one_trial():
    heads = 0
    for flip in range(3):
        if random.random() < 0.5:
            heads = heads + 1
    return heads

tally = {0: 0, 1: 0, 2: 0, 3: 0}
for run in range(RUNS):
    x = one_trial()
    tally[x] = tally[x] + 1

running = 0
print("x count share running_share")
for x in [0, 1, 2, 3]:
    running = running + tally[x]
    print(x, tally[x], tally[x] / RUNS, running / RUNS)
```

```plaintext
x count share running_share
0 1023 0.127875 0.127875
1 3025 0.378125 0.506
2 2962 0.37025 0.87625
3 990 0.12375 1.0
```

The model predicts counts of 1000, 3000, 3000 and 1000 out of 8000. The simulation comes close but does not match exactly. The `share` column estimates each value's probability, and `running_share` estimates the probability of "this value or less".

#### Step 3: The probability mass function (PMF)

Picture 1 unit of clay, which stands for all the probability. It is split into lumps, and each lump sits on a possible value. **Mass** means the size of a lump.

The **probability mass function (PMF)** gives the lump at each value:

$$
p(x) = P(X = x)
$$

Capital $X$ is the random variable. Small $x$ is a particular number you ask about.

For our coin, $p(0)=1/8$, $p(1)=3/8$, $p(2)=3/8$ and $p(3)=1/8$. A number outside the support (the set of possible values) gets no clay, so $p(1.5)=0$.

Every PMF has no negative lumps, and its lumps add to 1.

#### Step 4: The cumulative distribution function (CDF)

**Cumulative** means "piled up so far". The **cumulative distribution function (CDF)** collects all the probability at $x$ **or to its left**:

$$
F(x) = P(X \le x)
$$

Build it as a running total of the PMF:

| $x$ | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| PMF $p(x)$ | 1/8 | 3/8 | 3/8 | 1/8 |
| CDF $F(x)$ | 1/8 | 4/8 | 7/8 | 8/8 |

$F$ answers for **every** number, not only the four in the table. For example, $F(1.7) = 4/8$ because "at most 1.7 heads" means 0 or 1 head. Also, $F(-2)=0$ and $F(10)=1$.

#### Step 5: See both graphs

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 290" width="100%" role="img" aria-label="PMF bar chart and CDF staircase for heads in 3 flips (svg_diagram)" font-family="sans-serif" font-size="12" fill="currentColor">  
<title>PMF bars and CDF staircase for heads in 3 flips (svg_diagram)</title>  
<line x1="55" y1="240" x2="305" y2="240" stroke="currentColor" />  
<line x1="55" y1="240" x2="55" y2="30" stroke="currentColor" />  
<g fill="`#3b82f6`" fill-opacity="0.55" stroke="`#3b82f6`">  
<rect x="61" y="215" width="58" height="25" />  
<rect x="121" y="165" width="58" height="75" />  
<rect x="181" y="165" width="58" height="75" />  
<rect x="241" y="215" width="58" height="25" />  
</g>  
<g text-anchor="middle">  
<text x="90" y="208">1/8</text><text x="150" y="158">3/8</text><text x="210" y="158">3/8</text><text x="270" y="208">1/8</text>  
<text x="90" y="256">0</text><text x="150" y="256">1</text><text x="210" y="256">2</text><text x="270" y="256">3</text>  
<text x="180" y="280">PMF: lump at each value (svg_diagram)</text>  
</g>  
<text x="48" y="44" text-anchor="end">1</text>  
<line x1="51" y1="40" x2="55" y2="40" stroke="currentColor" />  
<line x1="410" y1="240" x2="700" y2="240" stroke="currentColor" />  
<line x1="410" y1="240" x2="410" y2="30" stroke="currentColor" />  
<g stroke="`#3b82f6`" stroke-width="3">  
<line x1="414" y1="240" x2="455" y2="240" />  
<line x1="460" y1="215" x2="515" y2="215" />  
<line x1="520" y1="140" x2="575" y2="140" />  
<line x1="580" y1="65" x2="635" y2="65" />  
<line x1="640" y1="40" x2="695" y2="40" />  
</g>  
<g stroke="`#3b82f6`" stroke-dasharray="4 3">  
<line x1="460" y1="235" x2="460" y2="220" />  
<line x1="520" y1="210" x2="520" y2="145" />  
<line x1="580" y1="135" x2="580" y2="70" />  
<line x1="640" y1="60" x2="640" y2="45" />  
</g>  
<g fill="`#3b82f6`">  
<circle cx="460" cy="215" r="4.5" /><circle cx="520" cy="140" r="4.5" /><circle cx="580" cy="65" r="4.5" /><circle cx="640" cy="40" r="4.5" />  
</g>  
<g fill="none" stroke="`#3b82f6`" stroke-width="2">  
<circle cx="460" cy="240" r="4.5" /><circle cx="520" cy="215" r="4.5" /><circle cx="580" cy="140" r="4.5" /><circle cx="640" cy="65" r="4.5" />  
</g>  
<text x="466" y="232">+1/8</text><text x="526" y="181">+3/8</text><text x="586" y="106">+3/8</text><text x="646" y="57">+1/8</text>  
<g text-anchor="end">  
<text x="403" y="44">1</text><text x="403" y="69">7/8</text><text x="403" y="144">4/8</text><text x="403" y="219">1/8</text><text x="403" y="244">0</text>  
</g>  
<g text-anchor="middle">  
<text x="460" y="256">0</text><text x="520" y="256">1</text><text x="580" y="256">2</text><text x="640" y="256">3</text>  
<text x="555" y="280">CDF: running total (svg_diagram)</text>  
</g>  
</svg>

**Reading the bars.** As in ch00.it08, probability is shown as area. Each bar has width 1, so its area equals its height, and the total area is 1.

**Reading the staircase.** It stays flat where there is no probability and jumps where there is some. **The jump height equals the PMF bar.** A filled dot shows the value of $F$ at the jump. An open dot shows a height that $F$ does *not* take there. The filled dot is on top because $\le$ includes the point.

#### Step 6: Interval probability as a CDF difference

To find $P(1 < X \le 3)$, start with everything up to 3, then remove everything up to 1:

$$
P(1 < X \le 3) = F(3) - F(1) = \tfrac88 - \tfrac48 = \tfrac48
$$

**Why it works.** The event $\{X \le b\}$ splits into two pieces that cannot both happen: $\{X \le a\}$ and $\{a < X \le b\}$. Their probabilities add, so for any $a \le b$:

$$
P(a < X \le b) = F(b) - F(a)
$$

The left end $a$ is **excluded** and the right end $b$ is **included**. For other endpoints (with $a < b$), add or remove the lump at the endpoint:

| Wanted | Compute | Adjustment |
| --- | --- | --- |
| $P(a < X \le b)$ | $F(b)-F(a)$ | none |
| $P(a \le X \le b)$ | $F(b)-F(a)+p(a)$ | put $a$ back |
| $P(a < X < b)$ | $F(b)-F(a)-p(b)$ | take $b$ out |
| $P(a \le X < b)$ | $F(b)-F(a)+p(a)-p(b)$ | both |

#### The structure in one picture

```mermaid
flowchart LR
    A["Outcomes with weights"] -->|"X assigns numbers"| B["Events X = x"]
    B -->|"add the weights"| C["PMF p(x)"]
    C -->|"running total"| D["CDF F(x)"]
    D -->|"jump height"| C
    D -->|"F(b) - F(a)"| E["P(a < X ≤ b)"]
```

**Invariant (always true here):** the PMF and CDF hold the same information. Running totals turn $p$ into $F$, and jump heights turn $F$ back into $p$.

### Worked → Faded Practice + Misconception Repair

#### Worked example: sum of two four-sided dice

Roll two fair four-sided dice (faces 1 to 4), and let $S$ be their sum. Find $P(4 < S \le 6)$ and $P(4 \le S \le 6)$.

**1. State the model.** The dice are fair and independent, so each of the $4 \times 4 = 16$ ordered pairs has probability $1/16$. *Why first? Without weights, there is nothing to add.*

**2. Count the pairs for each sum.** For example, $S=4$ comes from (1,3), (2,2) and (3,1). *Why ordered pairs? They are equally likely, while the sums are not.*

**3. Build both tables.**

| $s$ | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $p(s)$ | 1/16 | 2/16 | 3/16 | 4/16 | 3/16 | 2/16 | 1/16 |
| $F(s)$ | 1/16 | 3/16 | 6/16 | 10/16 | 13/16 | 15/16 | 16/16 |

*Check: the last CDF entry is 1, so no probability is missing.*

**4. Subtract.** $P(4 < S \le 6) = F(6) - F(4) = 13/16 - 6/16 = 7/16$. *Why subtract $F(4)$? It removes sums of 4 or less.*

**5. Adjust for the endpoint.** $P(4 \le S \le 6) = 7/16 + p(4) = 10/16$. *Why add? Step 4 removed the lump at 4, and this question wants it.*

#### Faded example: your turn

> [!question] Larger of two dice  
> Use the same two dice, and let $M$ be the larger number shown (or the shared number if they tie).
>
| $m$ | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| $p(m)$ | 1/16 | 3/16 | 5/16 | 7/16 |
| $F(m)$ | ? | ? | ? | ? |
>
> 1. Fill in $F$.
> 2. Find $P(1 < M \le 3)$.
> 3. Find $P(1 < M < 3)$.
> 4. Find $P(M > 2)$.

> [!check]- Answer & Why
>
> 1. $F$: 1/16, 4/16, 9/16, 16/16. Each entry is the previous one plus the new lump.
> 2. $F(3)-F(1) = 8/16$. This removes the value 1 and keeps 2 and 3.
> 3. $8/16 - p(3) = 3/16$. Only the value 2 lies strictly between 1 and 3.
> 4. $1 - F(2) = 12/16$. "More than 2" is the complement of "at most 2".

#### Misconception repair 1: "$F(x)$ is the probability that $X$ equals $x$"

**It is not.** $F(x)$ is the probability of $x$ **or less**. In the coin example:

- $F(2) = 7/8$, while $p(2) = 3/8$.
- $F(1.5) = 4/8$, although $X$ can never equal 1.5.
- $F(0)+F(1)+F(2)+F(3) = 20/8$. Probabilities of separate values could never total more than 1.

The two agree at the smallest possible value, where nothing lies to the left. That one match does not make a general rule.

#### Misconception repair 2: "$<$ and $\le$ always give the same probability"

**Counterexample:** $P(X < 2) = 4/8$, but $P(X \le 2) = 7/8$. The difference is exactly $p(2)=3/8$.

**Boundary condition:** swapping the signs changes nothing only when the endpoint carries zero probability. So $P(X<1.5) = P(X \le 1.5)$.

#### Defend the assumption: independence

Suppose you flip once and simply **copy** that result for flips 2 and 3. Each flip still shows heads half the time, but now $p(0)=p(3)=1/2$ and $p(1)=p(2)=0$.

The variable is still "number of heads", yet the PMF is completely different. A PMF belongs to a stated model, including how the flips depend on each other.

#### Spiral check: direction and base rates

> [!question] One PMF per coin type  
> A box holds 90% fair coins and 10% two-headed coins. You pick one at random and flip it 3 times, getting $X=3$. Someone says, "A two-headed coin always gives 3 heads, so this coin is surely two-headed." Imagine 800 picks and test the claim.

> [!check]- Answer & Why  
> Of 800 picks, 720 are fair, and $1/8$ of those (90) give 3 heads. The other 80 are two-headed, and all 80 give 3 heads.
>
> So $P(\text{two-headed} \mid X=3) = 80/170 \approx 0.47$, while $P(X=3 \mid \text{two-headed}) = 1$.
>
> The claim reverses the direction of conditioning. It also ignores the base rate: fair coins are so common that they produce more than half of all the 3-head results.

### Exit Check (Production & Transfer)

Work without looking back.

> [!question] 1. Build it from scratch  
> A bag holds 3 red and 2 blue marbles. Draw 2 without replacement, with every pair equally likely. Let $R$ be the number of red marbles.
>
> 1. Build the PMF and CDF tables.
> 2. Draw the bar chart and the staircase.
> 3. Find $P(0 < R \le 2)$ and $P(0 \le R < 2)$.
> 4. Explain in your own words why $F(b)-F(a)$ excludes $a$ but includes $b$.

> [!check]- Answer & Why  
> There are $\binom52 = 10$ pairs. No red: 1 pair. One red: $3 \times 2 = 6$ pairs. Two red: $\binom32 = 3$ pairs.
>
| $r$ | 0 | 1 | 2 |
| --- | --- | --- | --- |
| $p(r)$ | 0.1 | 0.6 | 0.3 |
| $F(r)$ | 0.1 | 0.7 | 1.0 |
>
> **Graphs:** the bars have heights 0.1, 0.6 and 0.3. The staircase is at 0 left of $r=0$, then jumps to 0.1 at 0, to 0.7 at 1 and to 1 at 2. At each jump, the upper dot is filled and the lower dot is open.
>
> $P(0<R\le2) = F(2)-F(0) = 0.9$.
>
> $P(0\le R<2) = F(2)-F(0)+p(0)-p(2) = 0.9+0.1-0.3 = 0.7$. As a check, $p(0)+p(1)=0.7$.
>
> **Why:** $F(b)$ contains every value up to and including $b$. Subtracting $F(a)$ removes every value up to and including $a$.

> [!question] 2. Transfer: a prize machine  
> A machine pays $W$ tokens. You are given only its CDF:
>
| Range of $w$ | $w<0$ | $0\le w<5$ | $5\le w<20$ | $20\le w<100$ | $w\ge100$ |
| --- | --- | --- | --- | --- | --- |
| $F(w)$ | 0 | 0.60 | 0.85 | 0.99 | 1 |
>
> 1. Recover the PMF.
> 2. Find $P(W=10)$ and $F(10)$.
> 3. Find $P(W>5)$, $P(W\ge5)$ and $P(2<W\le50)$.
> 4. A friend says, "$F(20)=0.99$, so $P(W<20)=0.99$." Explain the error.

> [!check]- Answer & Why
>
> 1. The jumps give $p(0)=0.60$, $p(5)=0.25$, $p(20)=0.14$ and $p(100)=0.01$. They add to 1.
> 2. $P(W=10)=0$ because there is no jump at 10. $F(10)=0.85$ because it includes the payouts 0 and 5.
> 3. $P(W>5) = 1-F(5) = 0.15$. $P(W\ge5) = 0.15+p(5) = 0.40$. $P(2<W\le50) = F(50)-F(2) = 0.99-0.60 = 0.39$.
> 4. $F(20)$ means $P(W\le20)$, which includes the lump at 20. So $P(W<20) = 0.99-0.14 = 0.85$.

**Ready to move on?** You should be able to build both tables, draw both graphs and handle all four endpoint cases unaided. If an endpoint tripped you up, circle that value on the staircase and ask, "Is its jump included?"

### Retention Anchors

**Core primitives**

- PMF: $p(x)=P(X=x)$, the lump **at** $x$.
- CDF: $F(x)=P(X\le x)$, everything **up to and including** $x$.
- Interval: $P(a<X\le b)=F(b)-F(a)$ for $a \le b$.

**Causal edges**

- Model assumptions → outcome weights → PMF → CDF.
- A lump of probability at $x$ → a jump of the same height at $x$.
- No probability in a stretch → a flat staircase there.

**Boundary conditions**

- This unit covers variables whose possible values can be listed one by one.
- $<$ and $\le$ differ exactly when the endpoint has $p>0$.
- A CDF never goes down. It starts at 0 far to the left and reaches or approaches 1 far to the right.
- A simulated tally **estimates** a PMF. The stated model **defines** it.
- Changing fairness or independence can change both graphs.
