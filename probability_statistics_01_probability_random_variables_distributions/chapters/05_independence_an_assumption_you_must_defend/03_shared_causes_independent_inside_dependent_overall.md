## Shared Causes: Independent Inside, Dependent Overall

### Advance Organizer

**Where this fits.** You can test independence with $P(A \text{ and } B) = P(A)\times P(B)$, and you can multiply across independent trials. This unit shows one common way that assumption fails, even when two things never touch each other.

**Refreshers**

- **Total probability:** an overall probability is the average of the group probabilities, each weighted by its group's share.
- **At least one:** for $n$ independent trials with the same probability $p$, $P(\text{at least one}) = 1-(1-p)^n$.

**Words used here**

- A **replica** is a second copy of a server (a computer that provides a service), kept so the service survives if one copy dies.
- A **rack** is the metal frame holding the computers, often with one shared electricity supply.
- A **redundant** part is a spare that does the same job as another.

**The problem it solves.** You buy two replicas so that both rarely fail together. How rarely is "rarely"?

### Entry Prediction

> [!question] Commit before reading on  
> Replicas A and B sit in one rack. Each one fails on 14% of days. Neither can affect the other. They share a power supply that is unstable on some days.
>
> On what percentage of days do **both** fail?
>
> (a) about 2% (b) about 5% (c) about 14%

> [!check]- Answer & Why  
> **(b), about 5%**, for the rack modeled below. The tempting answer is (a), from $0.14 \times 0.14 = 0.0196$.
>
> That product assumes that news about A tells you nothing about B. Here it does: A failing is a clue that the power is unstable today, which puts B at risk too. The 14% figures alone cannot give you the answer. You need to know what links the two.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete rack

One trial is one day. These are made-up teaching numbers:

| Power today | Share of days | Chance A fails | Chance B fails |
| --- | --- | --- | --- |
| **Fault** (unstable), called $F$ | 0.20 | 0.50 | 0.50 |
| **Normal**, called not $F$ | 0.80 | 0.05 | 0.05 |

Once the power state is set, A and B each get their own separate stroke of luck. Nothing passes from A to B.

```mermaid
flowchart TD
    F["Power state today<br/>fault 0.20, normal 0.80"]
    A["Does replica A fail?"]
    B["Does replica B fail?"]
    F -->|"sets A's chance"| A
    F -->|"sets B's chance"| B
```

There is no arrow between A and B. The power state is a **common cause**: one condition that changes the chances of both events.

#### Step 2: Simulate it

Save this as `rack.py` and run it.

```python
import random

def one_day():
    fault = random.random() < 0.20          # shared by both replicas
    p = 0.50 if fault else 0.05
    a = random.random() < p                 # A gets its own draw
    b = random.random() < p                 # B gets its own draw
    return fault, a, b

random.seed(1)
N = 1_000_000
n_a = n_b = n_both = 0
n_fault = a_fault = b_fault = both_fault = 0

for day in range(N):
    fault, a, b = one_day()
    n_a += a
    n_b += b
    n_both += a and b
    if fault:
        n_fault += 1
        a_fault += a
        b_fault += b
        both_fault += a and b

print("P(A)            ", n_a / N)
print("P(B)            ", n_b / N)
print("P(both)         ", n_both / N)
print("P(A) x P(B)     ", (n_a / N) * (n_b / N))
print("fault days: both", both_fault / n_fault)
print("fault days: AxB ", (a_fault / n_fault) * (b_fault / n_fault))
```

In Python, `True` counts as 1 and `False` as 0 when added, so `n_a += a` counts A's failures. The output:

```plaintext
P(A)             0.139668
P(B)             0.140119
P(both)          0.051727
P(A) x P(B)      0.019570140491999996
fault days: both 0.24837068074331917
fault days: AxB  0.24890966534296236
```

Look at the two pairs. Over **all days**, "both" is far from the product. Over **fault days only**, "both" matches the product closely.

#### Step 3: Worked Example by counting

Take 10,000 days that split exactly as the model says.

**1. Split by the cause.** This comes first because each replica's chance is only known once the power state is known. So there are 2,000 fault days and 8,000 normal days.

**2. Multiply inside each group.** Within one power state, A's luck and B's luck are separate, so the product rule is justified *there*.

- Fault days: $2000 \times 0.5 \times 0.5 = 500$ days with both failing.
- Normal days: $8000 \times 0.05 \times 0.05 = 20$ days with both failing.

**3. Fill in the rest of each group.**

| Group | Both fail | Only A | Only B | Neither | Total |
| --- | --- | --- | --- | --- | --- |
| Fault | 500 | 500 | 500 | 500 | 2,000 |
| Normal | 20 | 380 | 380 | 7,220 | 8,000 |
| **All days** | **520** | **880** | **880** | **7,720** | **10,000** |

**4. Add across groups.** The groups do not overlap and cover every day.

$$
P(A \text{ and } B) = \frac{520}{10000} = 0.052
$$

**5. Compare with the shortcut.** $P(A) = P(B) = 1400/10000 = 0.14$, so the shortcut gives $0.14^2 = 0.0196$. The true value is about **2.7 times larger**.

**6. Name the link.** A and B are linked through the shared power state.

$$
P(B \mid A) = \frac{520}{1400} \approx 0.37 \qquad \text{but} \qquad P(B) = 0.14
$$

Learning that A failed raises the chance that B failed. So A and B are **not independent**.

#### Step 4: Picture it (svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 470 275" width="100%" role="img" aria-label="Two unit squares, one for normal days and one for fault days (svg_diagram)">  
<text x="20" y="18" font-size="13" fill="currentColor">Normal days (80%)</text>  
<text x="250" y="18" font-size="13" fill="currentColor">Fault days (20%)</text>  
<rect x="20" y="28" width="200" height="200" fill="none" stroke="currentColor" />  
<rect x="20" y="28" width="10" height="200" fill="`#3b82f6`" fill-opacity="0.45" />  
<rect x="20" y="218" width="200" height="10" fill="`#f59e0b`" fill-opacity="0.55" />  
<rect x="250" y="28" width="200" height="200" fill="none" stroke="currentColor" />  
<rect x="250" y="28" width="100" height="200" fill="`#3b82f6`" fill-opacity="0.35" />  
<rect x="250" y="128" width="200" height="100" fill="`#f59e0b`" fill-opacity="0.45" />  
<text x="20" y="247" font-size="12" fill="currentColor">corner = 0.05 × 0.05</text>  
<text x="250" y="247" font-size="12" fill="currentColor">corner = 0.50 × 0.50</text>  
<text x="20" y="266" font-size="12" fill="currentColor">Blue (left strip): A fails. Orange (bottom strip): B fails.</text>  
</svg>

In each square, A is one straight vertical cut and B is one straight horizontal cut. The corner where they overlap is width × height. That is independence **inside one condition**. The all-days answer averages the two corner areas, weighted 0.80 and 0.20.

#### Step 5: The general rule

**Conditional independence given a cause** means that once you know the state of the cause, A and B are independent. Here it must hold in both states:

$$
P(A \text{ and } B \mid F) = P(A \mid F)\times P(B \mid F)
$$

$$
P(A \text{ and } B \mid \text{not } F) = P(A \mid \text{not } F)\times P(B \mid \text{not } F)
$$

When you do not know the state, combine them by total probability:

$$
P(A \text{ and } B) = P(F)\,P(A\mid F)\,P(B\mid F) \;+\; P(\text{not }F)\,P(A\mid \text{not }F)\,P(B\mid \text{not }F)
$$

The order is: **multiply inside each condition, then average.** The shortcut does the reverse: it averages first, then multiplies.

**Dependence created by mixing conditions** is the gap between those two orders. Pooling unlike days together produces a link that is absent within either kind of day.

### Faded Example

> [!question] Two network links in one trench  
> Two backup internet cables, A and B, run through the same street trench. Digging happens near the trench on 5% of days. On a digging day, each cable is cut with probability 0.40. Otherwise each fails with probability 0.02. Within each kind of day, they fail independently.
>
> **Step 1 (done).** The common cause is digging. Split the days: 0.05 and 0.95.
>
> **Step 2 (done).** $P(A) = 0.05\times0.40 + 0.95\times0.02 = 0.039$, and the same for B.
>
> **Step 3 (yours).** Find $P(\text{both fail})$.
>
> **Step 4 (yours).** Compare it with the shortcut and name the linking mechanism.

> [!check]- Answer & Why  
> **Step 3.** $0.05\times0.40^2 + 0.95\times0.02^2 = 0.008 + 0.00038 = 0.00838$. You multiply inside each kind of day because only there are the two cables unrelated.
>
> **Step 4.** The shortcut gives $0.039^2 = 0.001521$. The true value is about **5.5 times larger**. The link is shared exposure to digging: one cut cable is a clue that digging is happening, which endangers the other.

### First-Principles Mechanism & Misconceptions

#### Why a link appears

The chain has three links:

1. A fails.
2. That is evidence about the cause. By Bayes' rule, $P(F \mid A) = \dfrac{0.20\times0.50}{0.14} \approx 0.71$, up from 0.20.
3. A fault day is dangerous for B, so B's failure becomes more likely.

Information travels from A back to the cause and then to B. **Dependence does not require one event to physically affect the other.**

#### Misconception 1: "Redundant parts fail independently, so P(both) = p²"

> [!question] Predict  
> A team adds a third replica to the same rack. They claim all three fail together with probability $0.14^3$. Is that too high, too low, or right?

> [!check]- Refute & Repair  
> **Too low, by about 9 times.**
>
> - Claim: $0.14^3 \approx 0.0027$.
> - Repair: $0.20\times0.5^3 + 0.80\times0.05^3 = 0.025 + 0.0001 = 0.0251$.
>
> A spare protects only against causes it does not share. Nearly all of the triple failures come from fault days, and every replica is exposed to those.

#### Misconception 2: "Independent within each condition, so independent overall"

> [!question] Predict  
> A and B pass the product test on fault days and on normal days. Must they pass it on all days together?

> [!check]- Refute & Repair  
> **No.** The rack is a counterexample. It passes in both groups ($500/2000 = 0.5^2$ and $20/8000 = 0.05^2$), yet overall $0.052 \neq 0.0196$.
>
> **Repair:** write down *which condition* your independence claim assumes. "Independent given the power state" and "independent" are different claims.

#### When does mixing create dependence?

Let $c = P(F)$. Let $a_1, a_0$ be A's failure chances with and without the fault, and $b_1, b_0$ the same for B. When A and B are independent within each state:

$$
P(A \text{ and } B) - P(A)\,P(B) = c\,(1-c)\,(a_1-a_0)\,(b_1-b_0)
$$

For the rack: $0.2\times0.8\times0.45\times0.45 = 0.0324 = 0.052 - 0.0196$.

> [!note]- Why this formula holds  
> Write $a_1 = a_0 + d$ and $b_1 = b_0 + e$.
>
> - $P(A \text{ and } B) = a_0b_0 + c\,(a_0e + b_0d + de)$
> - $P(A)P(B) = (a_0+cd)(b_0+ce) = a_0b_0 + c\,(a_0e+b_0d) + c^2de$
>
> Subtracting leaves $c\,de - c^2de = c(1-c)\,de$.

This tells you the boundaries:

- **No link** if the state never varies ($c = 0$ or $c = 1$).
- **No link** if the cause leaves either A's chance or B's chance unchanged.
- **Positive link** if the cause pushes both chances the same way.
- **Negative link** if it pushes them in opposite directions.

#### When this model breaks

The calculation of 0.052 is only as good as the claim that power is the **only** link. It breaks if:

- a shared cooling fan or a bad software update also hits both replicas, or
- A's failure sends its work to B and overloads it. That is direct influence, not a common cause.

### Contrasting Cases

| Setup | What links A and B? | $P(A \text{ and } B)$ compared with $P(A)P(B)$ |
| --- | --- | --- |
| **Shared feed** (our rack) | Power state raises both chances | Larger: 0.052 vs 0.0196 |
| **Separate feeds**, each faulting on its own with chance 0.20 | **Non-example:** no common cause | Equal: both 0.0196 |
| **Hot corner** that raises only A's failure chance | **Non-example:** the condition changes only one | Equal |
| **Traffic switch** (below) | One condition raises one chance and lowers the other | Smaller |

**The traffic switch.** Each day, one of two machines is picked with equal chance to be busy, and the other is idle. A busy machine fails with probability 0.20 and an idle one with 0.02. Failures are independent once you know who is busy.

- $P(A) = P(B) = 0.5\times0.20 + 0.5\times0.02 = 0.11$
- $P(\text{both}) = 0.5\times(0.20\times0.02) + 0.5\times(0.02\times0.20) = 0.004$
- Shortcut: $0.11^2 = 0.0121$

Here A failing suggests A was busy, so B was probably idle and safe.

### Exit Check (Unassisted Production)

Write each answer before opening its key.

> [!question] 1. Mechanism recall  
> In two or three sentences, explain how A and B can be dependent although neither affects the other.

> [!check]- Answer & Why  
> A shared cause changes both chances. Seeing A fail is evidence about the state of that cause, which changes the chance that B fails. Within a known state the clue adds nothing, because you already know the state.
>
> A complete answer names the cause, the evidence step, and the effect on B.

> [!question] 2. Discrimination  
> For which can you use $P(A)\times P(B)$ directly, assuming no other links?
>
> - (i) Two home freezers on the same house electricity, which sometimes goes out.
> - (ii) Two freezers in different countries, on unrelated electricity supplies.
> - (iii) Two dice rolled by one person.

> [!check]- Answer & Why  
> **(ii) and (iii).** In (i), an outage is a common cause that pushes both chances up.
>
> Sharing a person in (iii) is not enough to create a link. In the usual fair-dice model, nothing about the person changes the chances from roll to roll in a way that affects both.

> [!question] 3. Novel transfer: compute and simulate  
> Two couriers deliver in the same city. It rains on 30% of days. Each is late with probability 0.40 in rain and 0.10 when dry, independently given the weather.
>
> 1. Find $P(\text{both late})$ and compare it with the shortcut.
> 2. Find $P(\text{second late} \mid \text{first late})$.
> 3. Write a simulation from scratch to check both.
> 4. Name the linking mechanism.

> [!check]- Answer & Why
>
> 1. $P(\text{late}) = 0.3\times0.4 + 0.7\times0.1 = 0.19$. Then $P(\text{both}) = 0.3\times0.16 + 0.7\times0.01 = 0.055$. The shortcut gives $0.19^2 = 0.0361$, which is too low.
> 2. $0.055 / 0.19 \approx 0.29$, higher than 0.19.
> 3. One working version:
>
> 
>
```python
import random

def one_day():
    rain = random.random() < 0.30
    p = 0.40 if rain else 0.10
    first = random.random() < p
    second = random.random() < p
    return first, second

random.seed(1)
N = 1_000_000
n_first = n_both = 0
for day in range(N):
    first, second = one_day()
    n_first += first
    n_both += first and second

print(n_both / N)        # near 0.055
print(n_both / n_first)  # near 0.29
```
>
> The weather must be drawn **once per day** and shared. Drawing it separately for each courier would erase the link.
>
> 4. Weather is the common cause, and mixing rainy and dry days creates the dependence.

> [!question] 4. Spiral link: at least one, and total probability  
> In the original rack, find $P(\text{at least one of A, B fails})$. Is $1-(1-0.14)^2$ too high or too low?

> [!check]- Answer & Why  
> Apply "at least one" inside each state, then average:
>
> $$
> 0.20\times(1-0.5^2) + 0.80\times(1-0.95^2) = 0.15 + 0.078 = 0.228
> $$
>
> The table agrees: $1 - 7720/10000 = 0.228$. The shortcut gives $1 - 0.86^2 = 0.2604$, which is **too high**.
>
> Failures cluster on the same days, so they cover fewer separate days. "Both" goes up while "at least one" goes down.

> [!question] 5. Direction of conditioning  
> A colleague says: "On fault days both fail only 25% of the time. So when both fail, there is only a 25% chance it was a fault day." Correct this.

> [!check]- Answer & Why  
> The colleague swapped $P(\text{both} \mid F) = 0.25$ with $P(F \mid \text{both})$. From the table:
>
> $$
> P(F \mid \text{both}) = \frac{500}{520} \approx 0.96
> $$
>
> Fault days are uncommon (a base rate of 0.20), but they produce nearly all the double failures. The reference group for the second question is the 520 double-failure days, not the 2,000 fault days. You need both the base rate and the failure chances.

> [!question] 6. Boundary check  
> Real logs cover 8,000 normal-power days. A failed on 400, B failed on 400, and both failed on 100. Does "the power state is the only link" survive?

> [!check]- Answer & Why  
> **No.** Independence within normal days predicts $8000\times0.05\times0.05 = 20$ double failures. Seeing 100 is five times as many, far more than ordinary chance variation would explain.
>
> Something else still links the replicas on normal days, such as cooling, software, or one failure overloading the other. The counts show that a link remains, but not which one. A model using only power would understate the risk.

### Retention Anchors

**Primitives**

- **Common cause:** one condition that changes the chances of both events.
- **Conditional independence:** the product rule holds once the condition is known.
- **Mixing:** pooling unlike conditions can create dependence.

**Causal edges**

- A fails → the bad condition is more likely → B's failure is more likely.
- Unknown cause → multiply **inside** each condition → average by the condition's share.

**Refuted**

- ✗ "Redundant means independent." A shared cause can make joint failure far more likely than $p^2$.
- ✗ "Independent in each group means independent overall." The rack is a counterexample.

**Defend before you multiply:** What could push both events at once? Have I conditioned on it? Is anything else still linking them?
