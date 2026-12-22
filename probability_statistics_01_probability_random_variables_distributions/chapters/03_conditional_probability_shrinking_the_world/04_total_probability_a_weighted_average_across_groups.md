## Total Probability: A Weighted Average Across Groups

### Advance Organizer

**Goal.** Find the overall rate of an event when the cases split into groups with different rates, and predict how that rate moves when the group sizes change.

**Words used here**

- **Request:** one job sent to a server, such as loading a page.
- **Error rate:** failed requests divided by all requests *in the group being discussed*.
- **Share:** the fraction of all requests that belongs to one group.
- **Weight:** how much one group's rate counts in the total. Here the weight is the group's share.

**Refreshers**

- **The three axioms:** probabilities are never negative, the whole sample space has probability 1, and probabilities of non-overlapping events add.
- **Multiply along the branches:** $P(A \text{ and } E) = P(A)\times P(E \mid A)$.

**Links back.** Keep asking **"Out of what?"** of every rate. $P(E \mid A)$ means: filter to group $A$, then recount.

**When this procedure applies.** You know how cases split into groups, you know the event's rate inside each group, and you want the rate across everyone.

> [!question] Entry Prediction  
> A fleet handles 1,000 requests. Type A servers take 900 of them and fail on 2%. Type B servers take 100 and fail on 12%.
>
> 1. Is the overall error rate 3%, 7% or 14%?
> 2. Next week both error rates stay the same. Can the overall rate still change?

> [!check]- Answer & Why
>
> 1. **3%.** A produces $900 \times 0.02 = 18$ errors and B produces $100 \times 0.12 = 12$. That is 30 errors out of 1,000 requests. The answer 7% is the plain average $(2+12)/2$, which treats 100 requests as if they counted as much as 900. The answer 14% adds two rates that are measured out of different wholes.
> 2. **Yes.** If more requests go to B, a larger share of them faces the 12% rate. The worked example shows the overall rate doubling.

### Conceptual Why + Worked Example

#### Count first

| Server type | Requests | Errors | Successes | Error rate (out of what?) |
| --- | --- | --- | --- | --- |
| A | 900 | 18 | 882 | 18 out of 900 A requests = 0.02 |
| B | 100 | 12 | 88 | 12 out of 100 B requests = 0.12 |
| **All** | **1,000** | **30** | **970** | 30 out of 1,000 requests = **0.03** |

Errors can be added because they are counts of separate requests. The two rates cannot simply be added or averaged, because one is "out of 900" and the other is "out of 100".

#### Picture it

In the square below, each column's **width** is a group's share and each dark strip's **height** is its error rate. So each dark area is share × rate.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 395" role="img" style="max-width:100%;height:auto">  
<title>Fleet as a unit square (svg_diagram)</title>  
<rect x="0" y="0" width="600" height="395" fill="`#ffffff`" />  
<text x="60" y="28" font-family="sans-serif" font-size="15" fill="`#111111`">Total dark area = overall error rate (svg_diagram)</text>  
<rect x="60" y="50" width="360" height="300" fill="`#dbeafe`" stroke="`#1e3a8a`" />  
<rect x="420" y="50" width="40" height="300" fill="`#fef3c7`" stroke="`#92400e`" />  
<rect x="60" y="344" width="360" height="6" fill="`#1e3a8a`" />  
<rect x="420" y="314" width="40" height="36" fill="`#92400e`" />  
<text x="240" y="180" text-anchor="middle" font-family="sans-serif" font-size="15" fill="`#111111`">Type A: width 0.9</text>  
<text x="240" y="330" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">height 0.02, dark area 0.018</text>  
<text x="470" y="280" font-family="sans-serif" font-size="14" fill="`#111111`">Type B: width 0.1</text>  
<text x="470" y="325" font-family="sans-serif" font-size="13" fill="`#111111`">height 0.12</text>  
<text x="470" y="343" font-family="sans-serif" font-size="13" fill="`#111111`">dark area 0.012</text>  
<text x="260" y="375" text-anchor="middle" font-family="sans-serif" font-size="13" fill="`#111111`">width = share of requests (total 1)</text>  
<text x="35" y="200" text-anchor="middle" transform="rotate(-90 35 200)" font-family="sans-serif" font-size="13" fill="`#111111`">height = error rate (0 to 1)</text>  
</svg>

The whole square has area 1. The dark area is $0.018 + 0.012 = 0.030$. A wide column has a strong say in the total, and a thin column has a weak one.

#### Now name the pattern

A **partition** of the sample space is a set of groups that satisfies both rules:

1. **No overlap:** no case is in two groups.
2. **No gaps:** every case is in some group.

So each case lands in **exactly one** group. Here the experiment is "pick one of the 1,000 requests, each equally likely". Types A and B partition those requests.

```mermaid
flowchart LR
  S["One request picked at random"] -->|"P(A) = 0.9"| A["Type A"]
  S -->|"P(B) = 0.1"| B["Type B"]
  A -->|"P(E given A) = 0.02"| AE["A and E: 0.018"]
  B -->|"P(E given B) = 0.12"| BE["B and E: 0.012"]
  AE --> T["E: 0.018 + 0.012 = 0.030"]
  BE --> T
```

Let $E$ be the event "the request fails". For groups $G_1, G_2, \dots, G_k$ that form a partition (each with at least some cases), the **law of total probability** says:

$$
P(E) = \sum_{i=1}^{k} P(G_i)\times P(E \mid G_i)
$$

In words: for each group, multiply its share by its rate, then add.

**Why it works**

| Step | Reason |
| --- | --- |
| Cut $E$ into the pieces "$G_i$ and $E$" | No gaps, so every failure lands in some piece |
| Add the pieces' probabilities | No overlap, so no failure is counted twice |
| Write each piece as $P(G_i)\,P(E \mid G_i)$ | Multiply along that branch |

#### The five-step procedure, fully worked

**Problem.** Traffic is moved so that A takes 600 of every 1,000 requests and B takes 400. Both error rates stay the same. Find the overall rate.

| Step | Work | Why |
| --- | --- | --- |
| 1. Name the event | $E$ = request fails | Fixes what is being counted |
| 2. Check the partition | Each request goes to A or B, never both, and there is no third option | The adding step depends on this |
| 3. List shares and rates | Shares 0.6 and 0.4; rates 0.02 and 0.12 | Shares are out of all requests; rates are out of one group |
| 4. Multiply in each group | $0.6 \times 0.02 = 0.012$ and $0.4 \times 0.12 = 0.048$ | Gives each group's part of all requests |
| 5. Add and check | $0.012 + 0.048 = \mathbf{0.060}$ | It must lie between 0.02 and 0.12, and it does |

The overall rate **doubled**, although neither group got any worse.

**Why the check in step 5 always holds:** the shares are non-negative and add to 1. If every group had the highest rate, the total would equal that highest rate, so real rates cannot push it higher. The same argument works for the lowest rate.

#### How the mix moves the answer

Let $s$ be B's share, so A's share is $1-s$:

$$
P(E) = (1-s)(0.02) + s(0.12) = 0.02 + 0.10\,s
$$

| B's share $s$ | 0 | 0.1 | 0.4 | 0.5 | 1 |
| --- | --- | --- | --- | --- | --- |
| Overall rate | 0.02 | 0.03 | 0.06 | 0.07 | 0.12 |

With two groups and fixed rates:

$$
\text{change in overall rate} = \text{change in B's share} \times (\text{B's rate} - \text{A's rate})
$$

Moving from $s=0.1$ to $s=0.4$ gives $0.3 \times 0.10 = 0.03$.

The plain average, 0.07, appears only at $s=0.5$. With two groups, the plain average is right only if the shares are equal or the two rates are equal.

#### Check it by simulation

```python
import random

random.seed(42)          # same seed, same run
share_b = 0.1

def request_fails():
    # random.random() gives a number from 0 up to, not including, 1
    if random.random() < share_b:          # request goes to B
        return random.random() < 0.12
    return random.random() < 0.02          # request goes to A

trials = 200_000
errors = 0
for _ in range(trials):
    if request_fails():
        errors += 1

print(errors / trials)
```

The printed value should be close to 0.030, typically within 0.001. Change `share_b` to 0.4 and it should be close to 0.060. The simulation never uses the formula, so it is a separate check on it.

### Faded Example

A fleet now has three server types. Every request goes to exactly one.

| Type | Share of requests | Error rate | Share × rate |
| --- | --- | --- | --- |
| A | 0.5 | 0.01 | 0.005 |
| B | 0.3 | 0.04 | ____ |
| C | 0.2 | 0.10 | ____ |

> [!question] Fill the gaps
>
> 1. Why do A, B and C form a partition?
> 2. Fill the two blanks and find $P(E)$.
> 3. Between which two values must $P(E)$ lie?
> 4. A share of 0.1 moves from C to A, with all rates unchanged. Find the new $P(E)$.

> [!check]- Answer & Why
>
> 1. Every request goes to exactly one type, so there is no overlap and no gap. The shares also total $0.5+0.3+0.2=1$. A total of 1 is a useful check, but by itself it does not prove there is no overlap.
> 2. The blanks are $0.012$ and $0.020$, so $P(E) = 0.005+0.012+0.020 = 0.037$. In counts, that is $5+12+20=37$ errors per 1,000.
> 3. Between 0.01 and 0.10. The plain average of the rates is 0.05, which overstates the result because the worst type handles the fewest requests.
> 4. $0.6(0.01)+0.3(0.04)+0.1(0.10) = 0.006+0.012+0.010 = 0.028$. It fell by $0.009 = 0.1 \times (0.10-0.01)$, because that share now faces A's rate instead of C's.

### Boundary Conditions & Failure Modes

#### 1. Groups overlap

Out of 1,000 requests, 700 are reads and 500 are uploads. That totals 1,200, so 200 requests are **both** (think of a request that reads a file and uploads a copy).

| Non-overlapping piece | Requests | Errors |
| --- | --- | --- |
| Read only | 500 | 4 |
| Upload only | 300 | 15 |
| Both | 200 | 10 |
| **All** | **1,000** | **29** |

Reads have 14 errors out of 700 (0.02). Uploads have 25 out of 500 (0.05). Using these as two groups gives $0.7(0.02)+0.5(0.05)=0.039$, which is wrong. The 10 errors in "both" were counted twice. The true rate is 0.029.

**Fix:** use the three non-overlapping pieces as your groups.

#### 2. Some cases belong to no group

Out of 1,000 requests, 900 go to A (rate 0.02), 75 go to B (rate 0.12) and 25 go to an untracked server.

- A and B give $18 + 9 = 27$ errors.
- The untracked 25 could contain anywhere from 0 to 25 errors.
- So the overall rate is only known to lie between 0.027 and 0.052.

The value $27/975 \approx 0.028$ is the rate among **tracked** requests. It answers a different question.

#### 3. The wrong "whole" is used for the weights

Suppose there are 5 machines of type A and 5 of type B, but A receives 90% of requests. For a randomly picked **request**, the weights are 0.9 and 0.1, not 0.5 and 0.5.

#### 4. The rates change along with the mix

"Move traffic to B and the rate becomes 0.06" assumes B still fails 12% of the time under four times the load. That is an **explicit assumption** about the system. If B's rate rises under load, use the new rate.

#### 5. The condition gets reversed

In the first fleet, $P(E \mid B) = 12/100 = 0.12$: failures among B requests. But $P(B \mid E) = 12/30 = 0.40$: B requests among failures. Filter first, then recount.

### Exit Check (Unassisted Problem & Transfer)

Work these without looking back.

> [!question] 1. Unassisted problem  
> Old servers fail 5% of requests and take 30% of traffic. New servers fail 1% and take the rest. Every request goes to exactly one kind.
>
> (a) Find the overall error rate.  
> (b) Old servers' share drops to 10%, with rates unchanged. Predict the direction and size of the change, then verify it.

> [!check]- Answer & Why  
> (a) $0.3(0.05)+0.7(0.01)=0.015+0.007=0.022$.
>
> (b) The rate falls, because traffic leaves the worse group. The change is $0.2 \times (0.05-0.01)=0.008$, giving 0.014. Verify: $0.1(0.05)+0.9(0.01)=0.005+0.009=0.014$.

> [!question] 2. Transfer: parcel delivery  
> Last week there were 800 city parcels (5% late) and 200 rural parcels (25% late). This week there were 400 city parcels (4% late) and 600 rural parcels (20% late). A manager says, "Both areas improved, so the overall late rate must have fallen." Test the claim.

> [!check]- Answer & Why  
> Last week: $40 + 50 = 90$ late out of 1,000, or 9%. This week: $16 + 120 = 136$ late out of 1,000, or 13.6%. The claim is false. Each group improved, but many more parcels moved into the group with the higher late rate. This counterexample defeats the "must have fallen" claim.

> [!question] 3. Work backwards  
> Group A fails at 2% and group B at 12%, and together they form a partition. The overall rate is 4%.
>
> (a) What is B's share?  
> (b) What would you conclude if the reported overall rate were 15%?

> [!check]- Answer & Why  
> (a) $0.04 = 0.02 + 0.10s$, so $s = 0.2$.
>
> (b) It is impossible under this setup, since a weighted average of 2% and 12% cannot exceed 12%. A number is wrong, the rates belong to a different period, or some cases are outside both groups.

> [!question] 4. Is this a partition?  
> Requests are grouped as "took less than 100 ms" and "took more than 100 ms".

> [!check]- Answer & Why  
> Not necessarily. A request taking exactly 100 ms belongs to neither group, which leaves a gap. Use "less than 100 ms" and "at least 100 ms".

### Retention Anchors

**Decision triggers**

- "I know the rate in each group and want the rate for everyone."
- "The mix changed. What happens to the total?"

**Invariants**

- Each case is in exactly one group.
- Group shares add to 1.
- The overall rate lies between the lowest and highest group rates.
- Overall rate = sum of (share × rate).

**Error traps**

| Trap | Correction |
| --- | --- |
| "Average the rates." | Weight each rate by its group's share |
| "Rates did not change, so the total did not." | The shares can change the total |
| "The shares add to 1, so it is a partition." | Also check for overlap and gaps directly |
| "$P(E \mid B)$ and $P(B \mid E)$ are the same." | They are out of different wholes |

**Next Steps:** In "The Rare-Condition Test in 10,000 People", you will split a population into two groups, total one result across both, and then ask which group the people with that result came from.
