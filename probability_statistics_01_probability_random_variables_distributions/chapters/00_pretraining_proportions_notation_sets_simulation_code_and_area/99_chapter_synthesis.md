## Chapter 0 Synthesis: Pre-training: Proportions, Notation, Sets, Simulation Code and Area

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    N["Notation: f(x), inequalities, Σ"] -->|"says exactly which values qualify"| S["Sets as filters: OR, AND, NOT"]
    S -->|"picks out the part and the whole"| P["Proportion: part ÷ whole<br/>Out of what?"]
    P -->|"a share inside a share"| F["Fraction of a fraction: multiply"]
    K["Powers and factorials"] -->|"count possibilities for exact proportions"| P
    L["Trial loop: draw, test, count"] -->|"hits ÷ trials estimates"| P
    T["Trial functions, tallies, seeds"] -->|"organise and repeat"| L
    T -->|"counts per bin"| H["Histogram: area = proportion"]
    P -->|"height = proportion ÷ width"| H
    N -->|"Σ adds the bin areas to 1"| H
    K -->|"exact value to check code against"| C["Assumptions and counterexamples"]
    L -->|"gives evidence, not a general proof"| C
    F -->|"rates need the right reference group"| C
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure if swapped |
| --- | --- | --- | --- |
| Share **of all** vs share **of those** | The whole is the entire universe | The whole is an already filtered group | The answer uses the wrong denominator |
| A among B vs B among A | You divide the overlap by the size of B | You divide the overlap by the size of A | "Urgent among mobile" turns into "mobile among urgent" |
| Combine counts vs average percentages | You want the pooled rate: add parts, add wholes, divide once | You deliberately want each group to count equally | Small groups get too much weight |
| OR vs AND | At least one condition is enough | Both conditions are required | The set comes out too large or too small |
| $\text{choices}^{\text{positions}}$ vs $n!$ | Repeats are allowed, with the same choices each time | You order all $n$ different items once each | You count impossible orders or miss repeats |
| At least $k$ vs more than $k$ | $k$ counts | $k$ does not count | The boundary value is wrongly dropped or kept |
| $\sum_{x=a}^{b}$ vs `range(a, b)` | The top value $b$ is included | The stop value $b$ is excluded | The last term is lost; write `range(a, b + 1)` |
| `return` vs `print` | Other code needs the result | A person needs to see it | The function hands back `None` |
| Bar height vs bar area | You compare concentration per unit of width | You want the share in a bin | A tall narrow bar looks like the biggest group |
| Example vs counterexample | You show that one allowed case passes | You show that one allowed case fails | One pass gets treated as proof of "always" |

### Interleaved Practice Set

Write your own answer before opening each check.

> [!question] Problem 1: The support queue  
> There are 200 tickets. $M$ is the set of mobile tickets, with 80 members. $U$ is the set of urgent tickets, with 50 members. 20 tickets are in both.
>
> 1. How many tickets are in $M \cup U$?
> 2. What proportion of all tickets are in neither set?
> 3. What proportion of mobile tickets are urgent? What proportion of urgent tickets are mobile?

> [!check]- Answer & Why
>
> 1. $80 + 50 - 20 = 110$. The overlap was counted twice, so subtract it once.
> 2. $200 - 110 = 90$, and $90 / 200 = 45\%$. "Neither" means outside the union, within the universe of 200.
> 3. Urgent among mobile is $20 / 80 = 25\%$. Mobile among urgent is $20 / 50 = 40\%$. The part is the same, but the whole changes.
>
> **Check:** $\frac{80}{200} \times \frac{20}{80} = 0.40 \times 0.25 = 0.10$, which matches $20 / 200$.

> [!question] Problem 2: The suspicious estimate  
> A code has 3 positions. Each is a digit from 1 to 4, and repeats are allowed. This program is meant to estimate how often a code has a repeated digit.
>
> 
>
```python
import random

def has_repeat():
    a = random.randint(1, 4)
    b = random.randint(1, 4)
    c = random.randint(1, 4)
    return a == b or b == c

random.seed(7)
trials = 10_000
hits = 0
for i in range(trials):
    if has_repeat():
        hits += 1
print(hits / trials)
```
>
> 1. What is the exact proportion of codes with a repeat?
> 2. What proportion is the program actually estimating?
> 3. Would changing the seed fix it?

> [!check]- Answer & Why
>
> 1. There are $4^3 = 64$ codes. Codes with all digits different number $4 \times 3 \times 2 = 24$. So the codes with a repeat number $64 - 24 = 40$, and $40 / 64 = 0.625$.
> 2. The test misses `a == c`. The case `a == b` covers 16 codes, `b == c` covers 16, and 4 codes are in both. That gives $(16 + 16 - 4)/64 = 28/64 = 0.4375$.
> 3. No. A seed makes a run repeatable, not correct. The fix is `return a == b or b == c or a == c`.

> [!question] Problem 3: Read the area  
> A histogram summarises 50 request times in seconds. Each bin includes its left edge and excludes its right edge.
>
| Bin | $[0, 0.5)$ | $[0.5, 1)$ | $[1, 3)$ | $[3, 8)$ |
| --- | --- | --- | --- | --- |
| Count | 15 | 10 | 20 | 5 |
>
> 1. Find the four bar heights.
> 2. Which bar is tallest, and which bin holds the largest share?
> 3. What proportion took **at least** 1 second?
> 4. Can you find the proportion that took **more than** 3 seconds?

> [!check]- Answer & Why
>
> 1. The proportions are $0.3, 0.2, 0.4, 0.1$. Dividing by the widths $0.5, 0.5, 2, 5$ gives heights $0.6, 0.4, 0.2, 0.02$.
> 2. $[0, 0.5)$ is tallest, but $[1, 3)$ holds the largest share, $0.4$.
> 3. $0.4 + 0.1 = 0.5$.
> 4. Not exactly. The last bin includes times of exactly 3 seconds, and the histogram does not say how many there are. You only know the answer is at most $0.1$.

> [!question] Problem 4: Seven heads  
> A student sets `random.seed(1)`, simulates 10 fair coin flips, and suppose the tally shows 7 heads. Running the whole program again gives 7 heads again. The student says, "It repeated, so the chance of heads is 70%."
>
> 1. What is wrong with this argument?
> 2. Does this run refute the claim "10 fair flips always give exactly 5 heads"?

> [!check]- Answer & Why
>
> 1. The second run repeats the same draws under the same setup, so it adds no new evidence. The value $7/10 = 0.7$ is the proportion in that run, and 10 trials is a small whole.
> 2. Yes. Assuming the program correctly models 10 fair flips, a result of 7 heads is an allowed case that breaks "always exactly 5". Equally likely sides do not guarantee equal counts.

### Novel Transfer Challenge

> [!question] The courier ranking  
> A manager compares two couriers over 100 deliveries each.
>
| Courier | Sunny: on time / total | Rainy: on time / total |
| --- | --- | --- |
| A | 19 / 20 | 48 / 80 |
| B | 72 / 80 | 10 / 20 |
>
> The manager claims: "Whoever has the higher on-time rate in **every** weather type must have the higher rate overall."
>
> 1. Test the claim with these numbers.
> 2. Write each overall rate as $\sum_{c=1}^{2} w_c \, r_c$, where $w_c$ is the share of that courier's deliveries in weather $c$, and $r_c$ is the on-time rate in that weather.
> 3. Recompute both overall rates with a half-sunny, half-rainy mix, assuming each weather-specific rate stays the same.
> 4. Add one assumption that makes the manager's claim true, and argue why.

> [!check]- Answer & Why  
> **1. The claim is false.**
>
| Courier | Sunny | Rainy | Overall |
| --- | --- | --- | --- |
| A | $95\%$ | $60\%$ | $67/100 = 67\%$ |
| B | $90\%$ | $50\%$ | $82/100 = 82\%$ |
>
> A is higher in both weather types but lower overall. This meets the claim's condition and breaks its conclusion, so it is a counterexample.
>
> **2. Each term is a fraction of a fraction.**
>
> - A: $0.2 \times 0.95 + 0.8 \times 0.60 = 0.19 + 0.48 = 0.67$
> - B: $0.8 \times 0.90 + 0.2 \times 0.50 = 0.72 + 0.10 = 0.82$
>
> A's deliveries were mostly rainy, while B's were mostly sunny. The overall rates mix courier performance with weather mix. This reversal is known as **Simpson's paradox**.
>
> **3. With the same mix:**
>
> - A: $0.5 \times 0.95 + 0.5 \times 0.60 = 0.775$
> - B: $0.5 \times 0.90 + 0.5 \times 0.50 = 0.70$
>
> **4. Added assumption:** both couriers have the same weather mix. Then both sums use the same weights $w_c$. The weights are zero or positive and add to 1. If $r_c$ is higher for A in every weather type, then each term $w_c r_c$ is at least as large for A, and every term with a positive weight is strictly larger. So A's total is higher.
>
> The 50/50 calculation is one supporting example. The reasoning about the weights is the general argument.

**Carry forward:** before trusting any number, ask what was counted, out of what, and under which assumptions.
