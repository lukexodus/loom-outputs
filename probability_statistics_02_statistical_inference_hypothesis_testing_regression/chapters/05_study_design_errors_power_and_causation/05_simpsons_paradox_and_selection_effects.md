## Simpson's Paradox and Selection Effects

### Advance Organizer

In ch05.it03 you saw that random **sampling** supports generalizing to a population, while random **assignment** supports claims about cause. This unit shows what can go wrong when you compare groups that were not assigned at random, or keep only certain cases.

You will learn three ideas:

- **Stratification** means splitting the data into subgroups that share a value, such as "hard bugs", and comparing inside each one. One such subgroup is called a **stratum** (plural **strata**).
- **Simpson's paradox** is when the direction of a comparison inside every stratum reverses once the strata are lumped together.
- **Collider bias** is a false pattern created by filtering or splitting on something that two other things both influence.

> [!question] Entry Prediction  
> Two debugging tools are compared. A "fix rate" is the share of bugs fixed.
>
| Bug type | Tool A | Tool B |
| --- | --- | --- |
| Easy | 95% | 90% |
| Hard | 50% | 40% |
>
> Tool A wins on both types. Must Tool A have the higher fix rate over all bugs combined? Commit to yes or no, with a reason.

> [!check]- Answer & Why  
> **No.** An overall rate also depends on how many easy and hard bugs each tool received. A tool that mostly got hard bugs can have a low total even if it does better on each type.

### Intuition to Formalism (Concreteness Fading)

**Example: the concrete counts**

Each tool was used on 100 bugs. Engineers chose which tool to use, and they tended to reach for A on hard bugs.

| Bug type | Tool A fixed | Tool B fixed |
| --- | --- | --- |
| Easy | 19 of 20 = **95%** | 72 of 80 = 90% |
| Hard | 40 of 80 = **50%** | 8 of 20 = 40% |
| **Total** | 59 of 100 = 59% | 80 of 100 = **80%** |

A wins each row by 5 or 10 **percentage points** (the plain subtraction of two percentages). B wins the total by 21 points. Nothing is miscalculated. This is Simpson's paradox.

**The picture: a total is a balance point**

Each tool's total lies between its hard rate and its easy rate, closer to whichever has more bugs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 220" width="100%" role="img">  
<title>Totals as balance points between hard and easy fix rates (svg_diagram)</title>  
<rect x="0" y="0" width="660" height="220" fill="`#ffffff`" />  
<text x="20" y="22" font-size="14" fill="`#111111`">Totals as balance points (svg_diagram). Bigger circle = more bugs.</text>  
<text x="20" y="75" font-size="14" fill="`#1d4ed8`">Tool A</text>  
<line x1="180" y1="70" x2="540" y2="70" stroke="`#1d4ed8`" stroke-width="2" />  
<circle cx="180" cy="70" r="12" fill="`#1d4ed8`" />  
<circle cx="540" cy="70" r="6" fill="`#1d4ed8`" />  
<path d="M252 72 L244 88 L260 88 Z" fill="`#111111`" />  
<text x="160" y="52" font-size="12" fill="`#111111`">hard 50%</text>  
<text x="520" y="52" font-size="12" fill="`#111111`">easy 95%</text>  
<text x="232" y="103" font-size="12" fill="`#111111`">total 59%</text>  
<text x="20" y="145" font-size="14" fill="`#b45309`">Tool B</text>  
<line x1="100" y1="140" x2="500" y2="140" stroke="`#b45309`" stroke-width="2" />  
<circle cx="100" cy="140" r="6" fill="`#b45309`" />  
<circle cx="500" cy="140" r="12" fill="`#b45309`" />  
<path d="M420 142 L412 158 L428 158 Z" fill="`#111111`" />  
<text x="80" y="122" font-size="12" fill="`#111111`">hard 40%</text>  
<text x="480" y="122" font-size="12" fill="`#111111`">easy 90%</text>  
<text x="400" y="173" font-size="12" fill="`#111111`">total 80%</text>  
<line x1="100" y1="190" x2="580" y2="190" stroke="`#555555`" />  
<text x="90" y="208" font-size="12" fill="`#111111`">40%</text>  
<text x="330" y="208" font-size="12" fill="`#111111`">70%</text>  
<text x="565" y="208" font-size="12" fill="`#111111`">100%</text>  
</svg>

**Worked Example: compare on the same mix of bugs**

1. **Write each total as a weighted average.** A weight is the share of that tool's bugs in a stratum.
   - A: $0.2(95) + 0.8(50) = 59$
   - B: $0.8(90) + 0.2(40) = 80$
2. **Spot the unfairness.** The totals use different weights, so they mix up "which tool" with "which bugs".
3. **Pick one shared mix.** Across all 200 bugs, 100 are easy and 100 are hard, so use 0.5 and 0.5.
4. **Reapply it to both tools.**
   - A: $0.5(95) + 0.5(50) = 72.5$
   - B: $0.5(90) + 0.5(40) = 65$

On the same mix, A leads by 7.5 points.

**The abstract rule**

For strata $k$, a tool's total rate is

$$
\text{total} = \sum_k w_k \, p_k
$$

Here $p_k$ is the rate in stratum $k$, and $w_k$ is the share of **that tool's** cases in the stratum. The reweighted rate replaces each $w_k$ with a shared $W_k$:

$$
\text{reweighted} = \sum_k W_k \, p_k
$$

If A has the higher $p_k$ in every stratum and both use the same weights, A must have the higher result. A reversal therefore **requires different mixes**.

> [!question] Faded Example  
> Two checkout page designs are compared. The device (desktop or mobile) is fixed before a visitor sees either design.
>
| Device | Design X bought | Design Y bought |
| --- | --- | --- |
| Desktop | 24 of 30 | 63 of 90 |
| Mobile | 27 of 90 | 6 of 30 |
>
> 1. Find both rates for each device.
> 2. Find both totals.
> 3. Reweight both designs to the combined device mix.

> [!check]- Answer & Why
>
> 1. Desktop: X 80%, Y 70%. Mobile: X 30%, Y 20%. X wins both.
> 2. X: $51/120 = 42.5\%$. Y: $69/120 = 57.5\%$. Y wins the total.
> 3. Each device has 120 of the 240 visitors, so the weights are 0.5 and 0.5. X: 55%. Y: 45%.
>
> **Why:** X was shown mostly on mobile, where people buy less under either design. A shared mix removes that difference in device.

### First-Principles Mechanism & Misconceptions

**The numbers cannot choose for you**

To choose between the total and the strata, you need the **causal story**: what influenced what. An arrow $X \to Y$ means that changing $X$ can change $Y$.

```mermaid
flowchart TD
  subgraph S1["1. Common cause (confounder): stratify on it"]
    D["Bug difficulty"] --> T1["Tool chosen"]
    D --> F1["Bug fixed"]
    T1 --> F1
  end
  subgraph S2["2. Middle step: do not stratify for the total effect"]
    T2["Tool"] --> R["Reproducing test made"]
    R --> F2["Bug fixed"]
    T2 --> F2
  end
  subgraph S3["3. Common effect (collider): do not filter or stratify on it"]
    Q["Good code"] --> C["Project featured"]
    M["Good marketing"] --> C
  end
```

In story 1, difficulty affects both the tool chosen and the outcome. It is a confounder, so compare within difficulty. The reweighted result (A ahead) is the better answer, provided nothing else influenced both the choice and the outcome.

**Misconception 1: "The subgroup answer is always the right one"**

> [!question] Predict  
> Keep **exactly the same counts**, but change the story. Tools are now assigned by coin flip, giving 100 bugs each. The rows are no longer "easy" and "hard". They are "a reproducing test was made" (95% vs 90%) and "no test was made" (50% vs 40%). A reproducing test is a small program that triggers the bug on demand, and the tool helps create it. Which tool should you use to fix the most bugs?

> [!check]- Answer & Why  
> **Tool B: 80% against 59%.**
>
> **Refute:** B produced a test for 80 bugs and A for only 20. That is part of *how B fixes more bugs*. Forcing both tools onto a 50/50 mix erases B's advantage.
>
> **Repair:** To find the total effect of a choice, do not stratify on something the choice changes. Also, A's 20 "test made" bugs and B's 80 may be very different bugs, so the row comparisons are not clean cause-and-effect comparisons either.

**Misconception 2: "Adjusting for more variables always removes bias"**

"Adjusting for" a variable here means stratifying on it.

> [!question] Predict  
> There are 400 projects. Half have good code and half have good marketing, and the two are independent: each combination has 100 projects. A project is **featured** if it has good code, good marketing, or both. If you study only featured projects, will code quality and marketing still be independent?

> [!check]- Answer & Why  
> **No.** Only the 100 projects with neither quality are dropped.
>
| Group studied | Share with good code, given good marketing | Share with good code, given poor marketing |
| --- | --- | --- |
| All 400 projects | $100/200 = 50\%$ | $100/200 = 50\%$ |
| 300 featured | $100/200 = 50\%$ | $100/100 = 100\%$ |
>
> **Refute:** Looking only at featured projects makes good marketing seem to go with worse code, although neither affects the other.
>
> **Repair:** A featured project with poor marketing *must* have good code, or it would not be featured. "Featured" is a **collider** because two arrows run into it. This is one route to selection bias.

**Runnable experiment: how sure are we about A?**

Reweighting fixes the mix, but it does not remove chance variation. Return to story 1 and shuffle tool labels **only among bugs of the same difficulty**. This assumes that, within one difficulty level, the labels would be exchangeable if the tool made no difference.

Save and run this script. It also runs the unfair pooled test for comparison.

```python
import random

# one row per bug: (difficulty, tool, fixed)
def rows(diff, tool, fixed, n):
    return [(diff, tool, 1)] * fixed + [(diff, tool, 0)] * (n - fixed)

data = (rows("easy", "A", 19, 20) + rows("easy", "B", 72, 80)
      + rows("hard", "A", 40, 80) + rows("hard", "B", 8, 20))

def rate(rs, tool):
    x = [fixed for _, t, fixed in rs if t == tool]
    return sum(x) / len(x)

def pooled_gap(rs):
    return rate(rs, "A") - rate(rs, "B")

def stratified_gap(rs):
    total = 0
    for d in ["easy", "hard"]:
        s = [r for r in rs if r[0] == d]
        total += len(s) / len(rs) * (rate(s, "A") - rate(s, "B"))
    return total

def shuffle_labels(rs):
    labels = [t for _, t, _ in rs]
    random.shuffle(labels)
    return [(d, t, f) for (d, _, f), t in zip(rs, labels)]

def shuffle_within(rs):
    out = []
    for d in ["easy", "hard"]:
        out += shuffle_labels([r for r in rs if r[0] == d])
    return out

def p_value(gap, shuffle, reps=20000):
    seen = abs(gap(data))
    hits = sum(abs(gap(shuffle(data))) >= seen - 1e-12 for _ in range(reps))
    return (hits + 1) / (reps + 1)

random.seed(1)
print("pooled     gap", round(pooled_gap(data), 3), " p", round(p_value(pooled_gap, shuffle_labels), 4))
print("stratified gap", round(stratified_gap(data), 3), " p", round(p_value(stratified_gap, shuffle_within), 3))
```

**Output**

```plaintext
pooled     gap -0.21  p 0.002
stratified gap 0.075  p 0.391
```

**Reading the result**

- **The small pooled p-value is a trap.** It says a gap this large would be unusual if labels were shuffled across all bugs. It does not make difficulty comparable between the tools.
- **The stratified result is inconclusive.** A is 7.5 points ahead, but shuffling often produces gaps at least that large. This does not show that the tools are equal.
- **The formulas tell a similar story.** A normal approximation gives $p \approx 0.001$ pooled. For the stratified gap, using the separate observed rates, $SE \approx 0.068$, $p \approx 0.27$, and the 95% interval is about $-6$ to $+21$ points. Its p-value differs from 0.391 largely because small counts move in steps, while the normal curve is smooth.

**Boundary conditions**

- Stratifying on difficulty handles difficulty only. Another confounder, such as engineer experience, could remain.
- Each stratum needs cases from both tools. Very small strata give noisy rates.
- If A wins in one stratum and B in another, report both, because one average hides the difference.
- Random assignment removes systematic influences on which tool a bug gets. Chance imbalance can still happen, and **blocking** (randomizing separately within each difficulty) controls it for difficulty.
- Random assignment does not protect you if you later filter on something the tool changed, such as keeping only completed sessions.

### Contrasting Cases

**Example 1: kidney stones (real data, Charig et al., 1986)**

The study compared success rates for open surgery and a keyhole method through the skin. Patients were not randomly assigned.

| Stone size | Open surgery | Keyhole method |
| --- | --- | --- |
| Small | 81 of 87 = **93%** | 234 of 270 = 87% |
| Large | 192 of 263 = **73%** | 55 of 80 = 69% |
| Total | 273 of 350 = 78% | 289 of 350 = **83%** |

Open surgery was used more on large stones. Stone size came before treatment, so stratify on it. Reweighted to the combined mix, the rates are about 83% for open surgery and 78% for the keyhole method. This illustrates the reasoning and is not current treatment advice.

**Non-example: same mix, no reversal**

| Bug type | Tool A | Tool B |
| --- | --- | --- |
| Easy | 45 of 50 = 90% | 40 of 50 = 80% |
| Hard | 25 of 50 = 50% | 20 of 50 = 40% |
| Total | 70% | 60% |

Difficulty changes the fix rate a lot, but both tools got the same mix. The total points the same way as each row.

**Side by side**

| Case | What the extra variable is | Sound comparison for the causal question |
| --- | --- | --- |
| Bug difficulty, engineers choose | Common cause | Within strata, then a shared mix |
| Kidney stone size | Common cause | Within strata, then a shared mix |
| Reproducing test | Middle step | Total, given random assignment |
| Featured status | Common effect | All projects, without filtering on it |
| Equal-mix bugs | Balanced across tools | Total and strata agree in direction |

### Exit Check (Unassisted Production)

Answer each without looking back.

> [!question] 1. Mechanism recall  
> Explain how A can win in every stratum yet lose the total. What must differ between A and B?

> [!check]- Answer & Why  
> Each total is a weighted average of that option's stratum rates. The weights (mixes) must differ. If A's cases sit mostly in a low-success stratum and B's mostly in a high-success one, A's total can fall below B's.

> [!question] 2. Discrimination  
> For each case, say whether you would stratify on the named variable, and why.
>
> - (a) **Age** affects who takes a drug and who recovers.
> - (b) A drug lowers **blood pressure**, which reduces strokes. You want the drug's whole effect on strokes.
> - (c) Two unrelated illnesses each make **hospital admission** more likely. You study their link using admitted patients only.

> [!check]- Answer & Why
>
> - (a) **Yes.** Age is a common cause, so comparing similar ages reduces its distortion.
> - (b) **No.** Blood pressure after treatment is a middle step. Holding it fixed removes part of the effect you want.
> - (c) **No.** Admission is a collider. Keeping only admitted patients can create a link. Study a sample that includes people not admitted.

> [!question] 3. Novel transfer
>
| Condition on arrival | Hospital H survived | Hospital J survived |
| --- | --- | --- |
| Serious | 240 of 400 | 50 of 100 |
| Mild | 95 of 100 | 360 of 400 |
>
> Compute the totals and the rates on a shared mix. Which comparison better informs hospital choice, and what assumption does it need?

> [!check]- Answer & Why  
> Totals: H $335/500 = 67\%$, J $410/500 = 82\%$. Within strata: serious 60% vs 50%, mild 95% vs 90%. The combined mix is 50/50, giving H 77.5% and J 70%.
>
> Use the stratified comparison, which favors **H**. Condition on arrival affects both where patients go and whether they survive. This assumes condition was measured before hospital care could change it, and that no other important difference between the patient groups remains.

> [!question] 4. Spiral link: independence and assignment (ch00.it06, ch05.it03)  
> In the first bug table, compare $P(\text{Tool A})$ with $P(\text{Tool A} \mid \text{easy})$. Are tool and difficulty independent? How would coin-flip assignment within each difficulty change the study, and what would it still not tell you?

> [!check]- Answer & Why  
> $P(A) = 100/200 = 50\%$, but $P(A \mid \text{easy}) = 20/100 = 20\%$. They are **not independent** in this data.
>
> Randomizing within each difficulty, with equal shares, gives both tools the same difficulty mix and removes the engineer's choice from assignment. That supports a causal claim about the bugs studied, allowing for chance. It does not by itself show that the result holds for other teams or kinds of bugs.

### Retention Anchors

**Key Points**

- A total is a weighted average, and different weights can reverse a comparison.
- Common cause: $T \leftarrow Z \rightarrow Y$. Stratify on $Z$.
- Middle step: $T \rightarrow Z \rightarrow Y$. Do not stratify on $Z$ when you want the total effect.
- Common effect: $X \rightarrow Z \leftarrow Y$. Do not filter or stratify on $Z$.
- **Refuted:** more adjustment is not always better.
- **Refuted:** subgroup results are not automatically the right answer.
- A small p-value cannot repair an unfair comparison.

**Next Steps**

Continue to ch05.it06, Write the Analysis Plan First. Practice by drawing the arrows for a study and naming which variables you will stratify on before you look at its results.
