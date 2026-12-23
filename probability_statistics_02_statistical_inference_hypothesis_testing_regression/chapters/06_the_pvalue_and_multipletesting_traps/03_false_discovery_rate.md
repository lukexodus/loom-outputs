## False Discovery Rate

### Advance Organizer

**Goal.** You will run the Benjamini–Hochberg procedure by hand and in code, and say exactly what its error guarantee does and does not promise.

**Refresher (Many Tests and Family-Wise Error).** Many tests give many chances for a false alarm. Bonferroni and Holm cap the **family-wise error rate (FWER)**, the chance of making *even one* false rejection.

**When this procedure applies.** You run many tests together, and you can tolerate a few false leads if most of the list is sound. An example is screening 100 compounds to decide which ones to re-test.

**Words used throughout**

| Term | Plain meaning |
| --- | --- |
| Family | The set of tests you correct together, fixed before seeing results |
| $m$ | Number of tests in the family |
| Discovery | A test where you reject the null |
| False discovery | A discovery whose null was actually true |
| $q$ | The error level you choose for the list, such as 0.10 |

---

> [!question] Entry Prediction  
> A lab tests 10 plant extracts for antibacterial effect. It sorts the 10 p-values and compares the smallest with 0.01, the next with 0.02, and so on.
>
| Rank | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- |
| p-value | 0.002 | 0.009 | 0.024 | 0.043 | 0.047 | 0.071 |
| Compare with | 0.01 | 0.02 | 0.03 | 0.04 | 0.05 | 0.06 |
>
> Ranks 7–10 are far above their comparison values. Rank 4 fails, but rank 5 passes. How many extracts would you reject: 3, 4, or 5? Write down your reason.

> [!check]- Answer & Why  
> **5.** The Benjamini–Hochberg rule finds the **last** rank that passes, then rejects that one and everything smaller, including rank 4.
>
> Answering 3 means stopping at the first failure. Answering 4 means judging each rank separately. Both treat the comparison as a verdict on one test, but it is really used to choose **one cutoff for the whole list**.

---

### Conceptual Why + Worked Example

#### What is being controlled

Imagine we could secretly see which nulls are true. In one study, let $R$ be the number of discoveries and $V$ the number that are false. The **false discovery proportion** of that study is

$$
\text{FDP}=\frac{V}{\max(R,1)}
$$

The $\max(R,1)$ only prevents dividing by zero: a study with no discoveries scores 0.

If 10 extracts are flagged and 2 are duds, the FDP is $2/10=0.20$. In real work you never see $V$.

The **false discovery rate (FDR)** is the long-run average of the FDP over many repetitions of the study:

$$
\text{FDR}=E[\text{FDP}]
$$

This is the same kind of promise as 95% coverage. In the coverage experiment, 95% described the interval *procedure* over repeated samples. Here, $q$ describes the *rejection procedure* over repeated studies.

#### The procedure on 10 extracts, $q=0.10$

**Step 1: Fix the family and $q$.** Here $m=10$ and $q=0.10$. *Why:* choosing either one after seeing results lets the results choose the standard.

**Step 2: Sort the p-values, smallest first.** The notation $p_{(k)}$ means the $k$-th smallest. *Why:* the procedure asks how small the $k$ best results are as a group.

**Step 3: Give each rank its line value, $\dfrac{k}{m}q$.** *Why:* a longer list of discoveries is allowed a looser cutoff.

| Rank $k$ | Extract | $p_{(k)}$ | Line $0.01k$ | On or under? | Decision |
| --- | --- | --- | --- | --- | --- |
| 1 | E | 0.002 | 0.01 | yes | reject |
| 2 | C | 0.009 | 0.02 | yes | reject |
| 3 | H | 0.024 | 0.03 | yes | reject |
| 4 | J | 0.043 | 0.04 | **no** | **reject** |
| 5 | A | 0.047 | 0.05 | yes (last pass) | reject |
| 6 | F | 0.071 | 0.06 | no | keep |
| 7 | D | 0.21 | 0.07 | no | keep |
| 8 | I | 0.37 | 0.08 | no | keep |
| 9 | B | 0.62 | 0.09 | no | keep |
| 10 | G | 0.88 | 0.10 | no | keep |

**Step 4: Find the largest passing rank, $k^*=5$.** *Why:* it gives the longest list that still meets the standard explained below.

**Step 5: Reject ranks 1 through $k^*$.** The cutoff is $p=0.047$. *Why:* if J's neighbor with a *larger* p-value (A) is rejected, J's stronger evidence must be too.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 -30 600 420" style="max-width:600px;width:100%;font-family:sans-serif;font-size:12px" fill="currentColor" role="img" aria-label="(svg_diagram) Benjamini-Hochberg step-up plot for 10 extracts">  
<text x="60" y="-12" font-size="14" font-weight="bold">(svg_diagram) Step-up line, 10 extracts, q = 0.10</text>  
<path d="M60 20 V340 H560" stroke="currentColor" fill="none" />  
<text x="24" y="344">0</text><text x="24" y="284">0.02</text><text x="24" y="224">0.04</text><text x="24" y="164">0.06</text><text x="24" y="104">0.08</text><text x="24" y="44">0.10</text>  
<text x="104" y="358">1</text><text x="152" y="358">2</text><text x="200" y="358">3</text><text x="248" y="358">4</text><text x="296" y="358">5</text><text x="344" y="358">6</text><text x="392" y="358">7</text><text x="440" y="358">8</text><text x="488" y="358">9</text><text x="534" y="358">10</text>  
<text x="270" y="380">rank k</text>  
<path d="M60 340 L540 40" stroke="`#3b82f6`" stroke-width="2" fill="none" />  
<text x="440" y="62" fill="`#3b82f6`">line = 0.01 × k</text>  
<path d="M60 199 H540" stroke="`#ea580c`" stroke-width="1.5" stroke-dasharray="6 4" fill="none" />  
<text x="420" y="193" fill="`#ea580c`">cutoff p = 0.047</text>  
<circle cx="108" cy="334" r="5" /><circle cx="156" cy="313" r="5" /><circle cx="204" cy="268" r="5" /><circle cx="252" cy="211" r="5" /><circle cx="300" cy="199" r="5" />  
<circle cx="348" cy="127" r="5" fill="none" stroke="currentColor" stroke-width="2" />  
<path d="M396 20 l6 10 h-12 z M444 20 l6 10 h-12 z M492 20 l6 10 h-12 z M540 20 l6 10 h-12 z" fill="none" stroke="currentColor" />  
<text x="384" y="12">0.21</text><text x="432" y="12">0.37</text><text x="480" y="12">0.62</text><text x="528" y="12">0.88</text>  
<text x="264" y="236">rank 4: above the line, still rejected</text>  
<text x="320" y="113">rank 6: kept</text>  
<text x="80" y="60">filled = rejected</text><text x="80" y="76">hollow = kept (triangles are off the scale)</text>  
</svg>

#### Why this line?

Suppose you reject every p-value up to some cutoff $t$, and this gives $R$ discoveries.

- Under a true null, p-values are uniform, so each true null slips under $t$ with probability $t$.
- There are at most $m$ true nulls, so you expect at most about $mt$ false discoveries.
- The false share is therefore roughly $mt/R$ or less.

Demanding $mt/R\le q$ gives $t\le qR/m$. With $t=p_{(k)}$ and $R=k$, that is exactly the line.

| Cutoff $t$ | Discoveries $R$ | Rough share $10t/R$ | Within 0.10? |
| --- | --- | --- | --- |
| 0.043 | 4 | 0.108 | no |
| 0.047 | 5 | 0.094 | **yes** |
| 0.071 | 6 | 0.118 | no |

Rank 4 cannot justify its own cutoff. The cutoff at rank 5 can, and it covers rank 4. This argument shows where the line comes from. It is not a proof, because $t$ is chosen from the data.

This is the **Benjamini–Hochberg (BH) procedure**, a "step-up" rule because it honors the highest passing rank.

**The guarantee.** Let $m_0$ be the unknown number of true nulls. With valid p-values and independent tests,

$$
\text{FDR}\le \frac{m_0}{m}\,q\le q
$$

The bound also holds under a certain form of **positive dependence**. Roughly, when luck pushes one test statistic toward "significant", it tends to push others the same way.

#### FDR versus family-wise control

| Rule at level 0.10 | Extracts rejected | What is limited |
| --- | --- | --- |
| No correction ($p\le0.10$) | 6 | Only each true null's own false-alarm chance |
| Bonferroni ($p\le0.01$) | 2 | FWER: chance of any false discovery |
| Holm | 2 (third value 0.024 exceeds $0.10/8$) | FWER |
| BH | 5 | FDR: average false share |

FDP is 0 when there is no false discovery, and at most 1 when there is one. So its average cannot exceed the chance of having one:

$$
\text{FDR}\le\text{FWER}
$$

Controlling FWER therefore also controls FDR, but not the other way round. BH finds more because it promises less. When **every** null is true, any discovery makes the FDP equal 1, so FDR and FWER are the same thing.

#### Check the average by simulation

Each simulated study has 100 one-sided tests. A true null draws $z$ from a standard normal curve. A real effect adds 3 to $z$. Because we build the world, we know which discoveries are false.

```python
import random
import math

def bh_cutoff(pvals, q):
    ranked = sorted(pvals)              # smallest first
    m = len(ranked)
    cutoff = 0                          # 0 means "reject nothing"
    for k in range(1, m + 1):           # k = rank 1, 2, ..., m
        p = ranked[k - 1]
        if p <= k * q / m:              # on or under the line?
            cutoff = p                  # keep the LAST pass
    return cutoff

def one_study(m_null, m_real, shared):
    luck = random.gauss(0, 1)           # one draw felt by every test
    pvals = []
    for i in range(m_null + m_real):
        own = random.gauss(0, 1)        # this test's private noise
        z = math.sqrt(shared) * luck + math.sqrt(1 - shared) * own
        if i >= m_null:                 # the last m_real tests are real
            z = z + 3
        pvals.append(0.5 * math.erfc(z / math.sqrt(2)))  # one-sided p
    return pvals

def run(m_null, m_real, shared, rule):
    random.seed(7)
    m = m_null + m_real
    total_share = 0
    over_10 = 0
    over_50 = 0
    total_real = 0
    for s in range(10000):
        pvals = one_study(m_null, m_real, shared)
        if rule == "bh":
            cutoff = bh_cutoff(pvals, 0.10)
        elif rule == "bonferroni":
            cutoff = 0.10 / m
        else:
            cutoff = 0.05               # no correction
        R = 0                           # discoveries
        V = 0                           # false discoveries
        for i in range(m):
            if pvals[i] <= cutoff:
                R = R + 1
                if i < m_null:
                    V = V + 1
        share = V / max(R, 1)           # 0 when R is 0
        total_share = total_share + share
        if share > 0.10:
            over_10 = over_10 + 1
        if share > 0.50:
            over_50 = over_50 + 1
        total_real = total_real + R - V
    print(rule, m_null, m_real, shared,
          round(total_share / 10000, 3), over_10 / 10000,
          over_50 / 10000, round(total_real / 10000, 1))

run(80, 20, 0, "raw")
run(80, 20, 0, "bonferroni")
run(80, 20, 0, "bh")
run(100, 0, 0, "bh")
run(98, 2, 0, "raw")
run(98, 2, 0, "bh")
run(80, 20, 0.8, "bh")
```

**Reading notes.** `sorted` returns the list from smallest to largest. `0.5 * math.erfc(z / math.sqrt(2))` is the area under the standard normal curve to the right of `z`. `shared = 0` makes the tests independent.

**Output, arranged as a table** (the last run is discussed under Boundary Conditions):

| True nulls / real | Rule | Average FDP | Studies with FDP > 0.10 | Studies with FDP > 0.50 | Real effects found |
| --- | --- | --- | --- | --- | --- |
| 80 / 20 | none | 0.174 | 80.5% | 0% | 18.2 |
| 80 / 20 | Bonferroni | 0.008 | 2.9% | 0% | 9.3 |
| 80 / 20 | BH | **0.080** | 36.0% | 0% | 16.3 |
| 100 / 0 | BH | **0.101** | 10.1% | 10.1% | 0 |
| 98 / 2 | none | 0.698 | 99.3% | 88.9% | 1.8 |
| 98 / 2 | BH | **0.100** | 19.6% | 4.2% | 1.1 |

The BH averages agree with the bound $\frac{m_0}{m}q$: 0.080, 0.100 and 0.098. The small excesses are Monte Carlo error.

This also extends what you learned about what a significant result is worth. With a fixed 0.05 cutoff, the false share moved from 0.17 to 0.70 when real effects became rarer. BH tightened its cutoff to hold the average, at the price of finding fewer real effects.

#### Two wrong readings

**Wrong: "Each discovery at FDR 10% has a 10% chance of being false."** The 10% is an average over the list and over repeated studies. The script below groups the BH discoveries from the 80/20 world by p-value. Run it after the code above.

```python
def by_size():
    random.seed(7)
    found = [0, 0, 0]
    wrong = [0, 0, 0]
    for s in range(10000):
        pvals = one_study(80, 20, 0)
        cutoff = bh_cutoff(pvals, 0.10)
        for i in range(100):
            p = pvals[i]
            if p <= cutoff:
                if p < 0.001:
                    b = 0
                elif p < 0.01:
                    b = 1
                else:
                    b = 2
                found[b] = found[b] + 1
                if i < 80:
                    wrong[b] = wrong[b] + 1
    for b in range(3):
        print(found[b], wrong[b], round(wrong[b] / found[b], 3))

by_size()
```

| Discovery's p-value | Discoveries | False | False share |
| --- | --- | --- | --- |
| below 0.001 | 93,766 | 781 | **0.8%** |
| 0.001 to below 0.01 | 64,326 | 7,193 | **11.2%** |
| 0.01 and above | 20,411 | 7,208 | **35.3%** |

All three groups passed the same procedure, yet their risks differ enormously. These exact shares belong to this simulated world. (Pooled together they give 8.5%, slightly different from the 8.0% *average of per-study shares*.)

**Wrong: "No single study can exceed 10% false discoveries at FDR 10%."** In the 80/20 world, 36% of studies did. When all nulls were true, about 10% of studies made discoveries, and in those studies **every** discovery was false. The other 90% scored 0, which brings the average to about 10%.

---

### Faded Example

Eight tests, $q=0.05$. The raw p-values are:

0.041, 0.0004, 0.030, 0.012, 0.52, 0.019, 0.024, 0.27

> [!question] Complete the procedure  
> **(a)** Fill in the blanks.
>
| $k$ | $p_{(k)}$ | Line $k \times 0.05/8$ | On or under? |
| --- | --- | --- | --- |
| 1 | 0.0004 | 0.00625 | yes |
| 2 | 0.012 | 0.01250 | yes |
| 3 | ___ | ___ | ___ |
| 4 | ___ | ___ | ___ |
| 5 | ___ | ___ | ___ |
| 6 | ___ | ___ | ___ |
| 7 | 0.27 | 0.04375 | no |
| 8 | 0.52 | 0.05000 | no |
>
> **(b)** $k^*=$ ___ , cutoff $=$ ___ , discoveries $=$ ___
>
> **(c)** Compute $mt/R$ at your cutoff and at the next larger p-value.
>
> **(d)** A colleague adds `else: break` beneath the `if` inside `bh_cutoff`. What cutoff does their version return here?

> [!check]- Answer & Why  
> **(a)**
>
| $k$ | $p_{(k)}$ | Line | On or under? |
| --- | --- | --- | --- |
| 3 | 0.019 | 0.01875 | no |
| 4 | 0.024 | 0.02500 | yes |
| 5 | 0.030 | 0.03125 | yes |
| 6 | 0.041 | 0.03750 | no |
>
> **(b)** $k^*=5$, cutoff 0.030, **5 discoveries**. Rank 3 is rejected despite missing its line narrowly, because rank 5 passes.
>
> **(c)** $8(0.030)/5=0.048\le0.05$, but $8(0.041)/6\approx0.055>0.05$. Extending the list to six would break the standard.
>
> **(d)** **0.012**, giving only 2 discoveries. `break` leaves the loop at rank 3, so ranks 4 and 5 are never examined. That is a different, stricter rule, not BH.

---

### Boundary Conditions & Failure Modes

#### Dependence between tests

The last simulation run sets `shared = 0.8`, so all tests in a study feel much of the same luck. This is positive dependence, and BH still covers it.

| 80 / 20 world, BH | Average FDP | Studies with FDP > 0.50 | Real effects found |
| --- | --- | --- | --- |
| Independent | 0.080 | 0% | 16.3 |
| Strong shared luck | 0.053 | **5.4%** | 15.2 |

The average stayed within the bound, but some studies went badly wrong: more than half their discoveries were false. A guarantee about the average does not limit that spread.

If the dependence is unknown, or tests can push against each other, the BH guarantee at $q$ is not assured. Related *two-sided* tests are also not automatically covered by the positive-dependence proof. A safe fallback, the **Benjamini–Yekutieli** adjustment, runs BH with a smaller level:

$$
\frac{q}{1+\frac12+\dots+\frac1m}
$$

For $m=100$ this divides $q$ by about 5.19, so it finds less.

#### Other ways it breaks

| Failure | Why it breaks |
| --- | --- |
| A test's assumptions fail, so its p-value is invalid | The line assumes true-null p-values are not too often small |
| You drop weak tests after seeing results, then run BH on the rest | $m$ is too small and the lines are too loose |
| You quote $q$ for a subgroup picked from the discoveries afterward | The guarantee covers the whole list BH produced |
| You pad the family with effects you already know are real | They raise every other result's rank and loosen its line |
| One false claim would be unacceptable | FDR permits false discoveries, so use FWER control |

**Padding, concretely.** Add 10 sure-thing controls with $p=0.00001$ to the extract study. Now $m=20$. Extract F ($p=0.071$) moves to rank 16, where the line is $16\times0.10/20=0.08$. F is now rejected although its data did not change. The easy controls dilute the false *share* without making F more believable.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A team tests 12 website changes, each for an increase in sign-ups. Treat the tests as independent and use $q=0.10$.
>
> 0.031, 0.44, 0.001, 0.068, 0.040, 0.93, 0.021, 0.090, 0.67, 0.028, 0.21, 0.063
>
> 1. Which p-values does BH reject?
> 2. How many would Bonferroni and Holm reject at level 0.10?
> 3. Write one accurate sentence reporting the BH result.

> [!check]- Answer & Why  
> **1.** Sort, then compare with $k\times0.10/12$:
>
| $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $p_{(k)}$ | 0.001 | 0.021 | 0.028 | 0.031 | 0.040 | 0.063 | 0.068 |
| Line | 0.0083 | 0.0167 | 0.0250 | 0.0333 | 0.0417 | 0.0500 | 0.0583 |
| Pass? | yes | no | no | yes | yes | no | no |
>
> Ranks 8–12 also fail. So $k^*=5$: reject **0.001, 0.021, 0.028, 0.031, 0.040**. Ranks 2 and 3 are included because a higher rank passes.
>
> **2.** Each rejects **1**. Bonferroni's cutoff is 0.0083. Holm's second cutoff is $0.10/11\approx0.0091$, which 0.021 exceeds.
>
> **3.** "BH at FDR 0.10 flagged 5 of 12 changes; the procedure limits the *average* false share over repeated studies to at most 10%, not the share in this particular list."

> [!question] Transfer  
> **A.** A report says: "We screened 400 bacterial strains using BH at $q=0.10$ and got 30 hits. So exactly 3 are false. Our 4 hits from desert soil are also at most 10% false. The top hit therefore has a 90% chance of being real." Find three errors.
>
> **B.** A company will advertise any of 6 health claims that tests significant. A single false claim could harm customers. Would you control FDR or FWER?
>
> **C.** A screen of 50 tests with no real effects anywhere uses BH at $q=0.10$. Its tests are independent. How often will it report at least one discovery, and what is its FDP when it does?

> [!check]- Answer & Why  
> **A.**
>
> - "Exactly 3" is wrong. The 10% is a long-run average, and this study's count of false hits is unknown.
> - The desert-soil claim is wrong. A subgroup picked from the hit list does not inherit the list's guarantee; all 4 could be false.
> - "90% for the top hit" is wrong. FDR is not a probability for one discovery. A very small p-value may well carry lower risk, but $q$ does not tell you how much.
>
> **B.** **FWER**, for example with Holm. The requirement is to avoid *any* false claim. FDR control would deliberately allow some false share.
>
> **C.** About **10%** of the time, and then the FDP is **1**. With all nulls true, FDR equals FWER, and for independent uniform p-values BH reaches the level $q$.

---

### Retention Anchors

**Which control should you use?**

```mermaid
flowchart TD
    A["Many tests in one family, fixed in advance"] --> B{"Is even one false discovery unacceptable?"}
    B -->|Yes| C["Control FWER, for example with Holm"]
    B -->|"No, a few false leads are tolerable"| D{"Are tests independent or suitably positively dependent?"}
    D -->|Yes| E["Benjamini-Hochberg at level q"]
    D -->|"Unknown or no"| F["Benjamini-Yekutieli adjustment"]
```

**Procedure in one line:** sort, compare $p_{(k)}$ with $kq/m$, find the **last** pass, reject everything up to it.

**Invariants**

- FDP belongs to one study. FDR is its average over many.
- $\text{FDR}\le\text{FWER}$, with equality when every null is true.
- At the same level, BH rejects everything Holm and Bonferroni reject, and often more.

**Error traps**

- Stopping at the first rank that fails.
- Reading $q$ as one discovery's chance of being false.
- Reading $q$ as a ceiling for one study.
- Forgetting the dependence condition.
- Changing the family after seeing p-values.

**Next:** Peeking and Optional Stopping.
