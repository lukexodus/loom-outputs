## Learning a Failure Rate from a Short Record

### Advance Organizer

**Where you are.** You can already update a belief with Bayes' rule: multiply each prior (your weight before the evidence) by its likelihood (how probable the evidence is if that possibility were true), then divide by the total to get the posterior (your weight after the evidence). You can also use lists, functions and loops to do repetitive arithmetic.

**What is new.** So far you have mostly updated between a few named possibilities. Here the unknown is a **number**: how often does this thing fail?

**The problem it solves.** A memo says: *"The new backup generator started in 20 out of 20 tests. Failure risk: zero."* A hospital must decide whether to rent a second generator for a planned power shutdown. You need to know what 20 clean starts can and cannot tell you.

> [!question] Entry Prediction  
> Suppose the generator really fails on 10% of starts. How often would 20 test starts still show **no failures at all**?
>
> A. Almost never (under 1 time in 1,000)  
> B. About 1 time in 100  
> C. About 1 time in 8
>
> Commit to one before opening the answer.

> [!check]- Answer & Why  
> **C.** Each start succeeds with chance 0.9. Multiplying along the path of 20 successes gives $0.9^{20} \approx 0.12$, about 1 time in 8.
>
> A generator that fails one start in ten is poor backup equipment, yet it passes this test fairly often. A clean record therefore cannot rule it out.

### Concrete-to-Abstract Model

#### Start with counts

We do not know the failure rate, so we list some possible values. This list is a **grid of candidate rates**: each entry is one "what if the true rate were this?"

Take four candidates: 0%, 5%, 10% and 20%. Before testing, give them equal weight. Picture 4,000 possible generators, 1,000 of each kind, and test every one 20 times.

| Candidate failure rate | Generators | Chance of 20 clean starts | Generators with a clean record | Share of clean records |
| --- | --- | --- | --- | --- |
| 0% | 1,000 | $1.00^{20} = 1.000$ | 1,000 | 67.0% |
| 5% | 1,000 | $0.95^{20} \approx 0.358$ | 358 | 24.0% |
| 10% | 1,000 | $0.90^{20} \approx 0.122$ | 122 | 8.2% |
| 20% | 1,000 | $0.80^{20} \approx 0.012$ | 12 | 0.8% |
| **Total** | 4,000 |  | **1,492** | **100%** |

You saw a clean record, so your generator is one of those 1,492. The last column is the posterior.

The way that weight is shared across the candidates is the **posterior spread**. It answers more than "what is the single best guess?" It shows which other rates are still believable, and how believable. Here the best single candidate is 0%, yet about 33% of the weight sits on 5% or higher.

#### The same steps as a structure

```mermaid
flowchart TD
    A["Grid of candidate rates"] --> B["Prior weight on each rate"]
    A --> C["Likelihood of the record under each rate"]
    E["Record: n trials, k failures"] --> C
    B --> D["Multiply prior by likelihood"]
    C --> D
    D --> F["Divide each product by the total"]
    F --> G["Posterior spread"]
    G --> H["Weight at or above a safety limit"]
    G --> I["Chance the next trial fails"]
    I --> J["Compare with the decision's flip point"]
```

#### The invariant

For each candidate rate $r$, after $n$ trials with $k$ failures:

$$
\text{posterior}(r) = \frac{\text{prior}(r) \times r^{k} \times (1-r)^{n-k}}{\text{sum of that same product over every candidate}}
$$

The term $r^k (1-r)^{n-k}$ is just "multiply along the path": one factor of $r$ for each failure and one factor of $(1-r)$ for each success.

**Zero observed failures** is the special case $k = 0$. The likelihood shrinks to $(1-r)^n$. Small rates keep a high likelihood, large rates lose it quickly, and no rate below 100% drops to exactly zero.

This assumes every trial has the same failure chance and that, at a given rate, one trial's result does not affect another's. If all 20 tests were run on mild days with a warm engine, they may say little about a cold start during a storm.

### Worked → Faded Practice + Misconception Repair

#### Worked example: a finer grid in code

Four candidates leave big gaps. Use 101 candidates instead: 0%, 1%, 2%, and so on up to 100%.

```python
# Step 1: build the grid of candidate rates
rates = []
for i in range(101):
    rates.append(i / 100)

# Step 2: a function that performs one Bayesian update
def update(prior, trials, failures):
    products = []
    for i in range(len(rates)):
        r = rates[i]
        likelihood = r**failures * (1 - r)**(trials - failures)
        products.append(prior[i] * likelihood)
    total = sum(products)          # add up the whole list
    posterior = []
    for p in products:
        posterior.append(p / total)
    return posterior

# Step 3: add up the weight at or above a chosen limit
def weight_at_or_above(weights, limit):
    total = 0
    for i in range(len(rates)):
        if rates[i] >= limit:
            total = total + weights[i]
    return total

# Step 4: equal prior weight on every candidate, then the record
flat = [1 / len(rates)] * len(rates)    # 101 equal weights
post = update(flat, 20, 0)

# Step 5: chance the next start fails (a weighted mean of the rates)
next_fail = 0
for i in range(len(rates)):
    next_fail = next_fail + rates[i] * post[i]

print("Weight on 0%:         ", round(post[0], 3))
print("Weight on 5% or more: ", round(weight_at_or_above(post, 0.05), 3))
print("Weight on 10% or more:", round(weight_at_or_above(post, 0.10), 3))
print("Weight on 20% or more:", round(weight_at_or_above(post, 0.20), 3))
print("Next start fails:     ", round(next_fail, 3))
```

Output:

```text
Weight on 0%:          0.189
Weight on 5% or more:  0.342
Weight on 10% or more: 0.111
Weight on 20% or more: 0.009
Next start fails:      0.041
```

#### Why each step is there

1. **The grid** turns "unknown rate" into a list you can loop over.
2. **The update** scores each candidate by how well it predicts the record. Dividing by the total makes the weights add to 1.
3. **The threshold sum** adds separate candidates, which cannot both be true, to answer "how likely is it that the rate is too high?"
4. **The flat prior** is a stated starting assumption, not a fact about generators.
5. **The weighted mean** multiplies along each path (this rate, then a failure) and adds across paths.

#### See the spread

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="12">  
<title>Posterior spread after 20 clean starts (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" fill="currentColor" font-size="14">Posterior spread after 20 clean starts (svg_diagram)</text>  
<g fill="`#4c78a8`">  
<rect x="55" y="50.6" width="21" height="189.4" /><rect x="82" y="85" width="21" height="155" /><rect x="109" y="113.5" width="21" height="126.5" /><rect x="136" y="137" width="21" height="103" /><rect x="163" y="156.3" width="21" height="83.7" />  
</g>  
<g fill="`#e4793b`">  
<rect x="190" y="172.1" width="21" height="67.9" /><rect x="217" y="185" width="21" height="55" /><rect x="244" y="195.6" width="21" height="44.4" /><rect x="271" y="204.2" width="21" height="35.8" /><rect x="298" y="211.3" width="21" height="28.7" /><rect x="325" y="217" width="21" height="23" /><rect x="352" y="221.6" width="21" height="18.4" /><rect x="379" y="225.3" width="21" height="14.7" /><rect x="406" y="228.3" width="21" height="11.7" /><rect x="433" y="230.7" width="21" height="9.3" /><rect x="460" y="232.7" width="21" height="7.3" /><rect x="487" y="234.2" width="21" height="5.8" /><rect x="514" y="235.4" width="21" height="4.6" /><rect x="541" y="236.4" width="21" height="3.6" /><rect x="568" y="237.2" width="21" height="2.8" /><rect x="595" y="237.8" width="21" height="2.2" />  
</g>  
<line x1="50" y1="240" x2="620" y2="240" stroke="currentColor" />  
<line x1="50" y1="230.1" x2="620" y2="230.1" stroke="currentColor" stroke-dasharray="5 4" />  
<text x="618" y="222" text-anchor="end" fill="currentColor">dashed: prior, about 1% each</text>  
<g fill="currentColor" text-anchor="middle">  
<text x="65.5" y="256">0%</text><text x="200.5" y="256">5%</text><text x="335.5" y="256">10%</text><text x="470.5" y="256">15%</text><text x="605.5" y="256">20%</text>  
<text x="335" y="278">candidate failure rate</text>  
</g>  
<text x="82" y="55" fill="currentColor">19% of weight on 0%</text>  
<text x="230" y="130" fill="currentColor">Orange, plus rates above 20%:</text>  
<text x="230" y="147" fill="currentColor">34% of the weight is on 5% or more</text>  
</svg>

The evidence moved weight toward low rates. It did **not** pile all of it onto zero.

#### From spread to decision

The figures here are invented for teaching. Renting a standby generator costs $20,000. If the main generator fails to start with no standby, the loss is $1,000,000. Assume the standby always works.

| Failure chance used | Expected value: no standby | Expected value: rent | Better choice |
| --- | --- | --- | --- |
| Memo: 0% | $0 | −$20,000 | No standby |
| Grid: 4.1% | about −$41,000 | −$20,000 | **Rent** |

The flip point is $20{,}000 / 1{,}000{,}000 = 2\%$. Reading "no failures" as "0%" reverses the decision.

**Does the prior drive this?** Change one input. Suppose a reference class of similar generators justified ruling out any rate above 10%, with equal weight on 0% through 10%. The chance of failure on the next start becomes about 3.1%. That is lower than 4.1% but still above 2%, so renting remains better.

#### Misconception repair

> [!warning] "No failures so far means the failure rate is essentially zero."  
> A clean record is what you expect from a perfect machine, but it is also a common result for an imperfect one. The evidence favors lower rates without singling out zero.

How much a clean record tells you depends on how long it is. These rows use the 101-rate grid and flat prior:

| Clean trials | Weight on exactly 0% | Weight on 5% or more | Chance next trial fails |
| --- | --- | --- | --- |
| 0 (prior only) | 1.0% | 95% | 50% |
| 5 | 5.8% | 74% | 14% |
| 20 | 19% | 34% | 4.1% |
| 100 | 64% | 0.6% | 0.6% |

More clean trials narrow the spread toward low rates. Even after 100, the chance of failure on the next trial is small but not zero.

**Link to calibration.** "It will not fail" is a 100% confidence claim. In a calibration table, claims in that bin must come true every time. Feeling sure after a run of successes does not make your hit rate match. Under this grid model, "the next start works" deserves about 96%.

**Link to base rates.** Your own 20 trials are one source of information. The record of comparable machines is another, and it belongs in the prior. Choose that reference class before looking for reasons your machine is special.

#### Faded practice 1: finish the code

> [!question] Fill the three blanks
>
> 
>
```python
def update(prior, trials, failures):
    products = []
    for i in range(len(rates)):
        r = rates[i]
        likelihood = ______________
        products.append(______________)
    total = sum(products)
    posterior = []
    for p in products:
        posterior.append(______________)
    return posterior
```
>
> Then predict: should `update(update(flat, 10, 0), 10, 0)` match `update(flat, 20, 0)`?

> [!check]- Answer & Why
>
> 1. `r**failures * (1 - r)**(trials - failures)` multiplies along the path of the record.
> 2. `prior[i] * likelihood` combines what you believed with what you saw.
> 3. `p / total` rescales the products so they add to 1.
>
> Yes, they match, apart from tiny computer rounding. In sequential updating, the first posterior becomes the next prior, and $(1-r)^{10} \times (1-r)^{10} = (1-r)^{20}$. This requires two **different** sets of 10 trials. Feeding the same 10 in twice would be double counting.

#### Faded practice 2: one failure appears

> [!question] Finish the table  
> The record is now 20 starts with **1 failure**. Use the four-candidate grid with equal priors. Use $0.9^{19} \approx 0.1351$ and $0.8^{19} \approx 0.0144$.
>
| Rate | Likelihood | Posterior |
| --- | --- | --- |
| 0% | $0 \times 1^{19} = 0$ | ? |
| 5% | $0.05 \times 0.95^{19} \approx 0.0189$ | ? |
| 10% | ? | ? |
| 20% | ? | ? |
>
> Then find the chance that the next start fails.

> [!check]- Answer & Why  
> Likelihoods for 10% and 20% are $0.10 \times 0.1351 \approx 0.0135$ and $0.20 \times 0.0144 \approx 0.0029$. The total is about $0.0353$. Equal priors cancel, so divide each likelihood by that total.
>
| Rate | Posterior |
| --- | --- |
| 0% | 0% |
| 5% | about 54% |
| 10% | about 38% |
| 20% | about 8% |
>
> Next-start failure chance: $0.54(0.05) + 0.38(0.10) + 0.08(0.20) \approx 0.081$, or about 8%.
>
> One failure removes 0% completely, because a machine that never fails cannot produce a failure. It also shifts weight toward the higher candidates.

#### Optional check by simulation

This draws many imaginary generators, keeps only those with clean records, and counts how many of them have a rate of 5% or more.

```python
import random
clean = 0
clean_but_risky = 0
for run in range(200000):
    r = random.choice(rates)       # pick one candidate, all equally likely
    failures = 0
    for start in range(20):
        if random.random() < r:
            failures = failures + 1
    if failures == 0:
        clean = clean + 1
        if r >= 0.05:
            clean_but_risky = clean_but_risky + 1
print(clean_but_risky / clean)
```

It should print a value close to 0.34, varying slightly between runs.

### Exit Check (Production & Transfer)

> [!question] Explain, then apply  
> **Explain.** In your own words, why does a clean record leave nonzero failure rates believable? Why does a longer clean record narrow the spread?
>
> **Apply.** A new supplier has delivered 10 shipments, none late. A policy memo says late delivery is "not a realistic risk."
>
> 1. Use candidate late rates of 0%, 10% and 30% with equal priors. Find the posterior and the chance the next shipment is late. You may use $0.9^{10} \approx 0.349$ and $0.7^{10} \approx 0.028$.
> 2. A backup order costs $5,000 and fully prevents a $100,000 loss from lateness. Should you buy it?
> 3. Name one thing in your grid that you would challenge before trusting that answer.

> [!check]- Answer & Why  
> **Explain.** A rate above zero still produces clean records some of the time, so seeing one cannot eliminate that rate. Each added success multiplies a candidate's likelihood by $(1-r)$. Higher rates have a smaller multiplier, so they lose weight faster.
>
> **1.** The likelihoods are 1, 0.349 and 0.028, for a total of 1.377. The posterior is about **72.6%, 25.3% and 2.1%**. The chance of a late shipment is $0.253(0.10) + 0.021(0.30) \approx 0.031$, or **3.1%**.
>
> **2.** The flip point is $5{,}000 / 100{,}000 = 5\%$. Since 3.1% is below it, this grid says **do not buy**. The expected loss without backup is about $3,100, compared with a $5,000 cost. A nonzero risk does not automatically justify paying for protection.
>
> **3.** Challenge the coarse grid: it puts one third of the prior on a supplier that is **never** late. With equal weights on every whole percent from 0% to 30%, the chance of lateness is about 7.4%. That is above 5%, so the choice flips to **buy**.
>
> A sound memo therefore states its grid and prior, justifies them from comparable suppliers, and reports that the decision is sensitive to them. You could also challenge whether the 10 shipments resemble future ones, for example if none occurred during a busy season.

### Retention Anchors

**Core primitives**

- **Grid of candidate rates:** a list of possible true failure rates, each given a prior weight.
- **Posterior spread:** how belief is shared across those rates after the evidence.
- **Zero observed failures:** a record with $k = 0$, whose likelihood under rate $r$ is $(1-r)^n$.

**Causal edges**

- Higher candidate rate → clean record less likely → more weight removed.
- More clean trials → weight shifts further toward low rates.
- One observed failure → the 0% candidate is eliminated.
- Different grid or prior → possibly a different posterior → possibly a different decision.

**Boundary conditions**

- The update assumes the trials share one failure rate and do not affect one another.
- Test conditions must resemble the conditions you care about.
- A rate left off the grid gets no weight, however much evidence arrives.
- The weight on exactly 0% depends strongly on how the grid is built. Report the weight above a meaningful limit and the chance the next trial fails.

**One sentence to keep:** "We have seen no failures" is a statement about the record; "it does not fail" is a much stronger statement that the record alone has not earned.
