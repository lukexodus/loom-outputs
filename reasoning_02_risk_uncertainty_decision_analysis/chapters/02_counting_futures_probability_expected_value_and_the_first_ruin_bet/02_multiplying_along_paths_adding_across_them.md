## Multiplying Along Paths, Adding Across Them

### Advance Organizer

**Where you are:** Chapter 2, *Counting Futures*. You can already draw a decision tree. This unit teaches you to put counts on its paths.

**Refreshers:**

- *Probability as a Share of Futures:* a 20% chance means that in 200 of 1,000 imagined cases, the thing happens.
- *Making Chance Happen in Code:* a random draw plus an if/else makes an event happen with a chosen chance.

**Problem solved:** high-stakes memos often say things like "both safeguards would have to fail, so the risk is tiny." You will learn to check that claim, which can be wrong by a large factor.

**Link back to decision trees:** a **chance node** is a point where something we do not control splits the future. A **leaf** is the end of one path. The branches at each node cover every case exactly once.

> [!question] Entry Prediction  
> A city water pumping station faces severe storms. The numbers are invented for teaching.
>
> - The station floods in 20% of storms.
> - Across all storms, its grid power fails 24% of the time.
> - When it floods, power fails 60% of the time. When it stays dry, power fails 15% of the time.
>
> Out of 1,000 storms, how many bring **both** a flood and a power failure? Is it $1{,}000 \times 0.20 \times 0.24$? Commit to a number and a reason.

> [!check]- Answer & Why  
> **120 storms**, not 48.
>
> Start with the 200 flooded storms. Power fails in 60% of *those*, which is 120. The 24% figure describes all storms mixed together, wet and dry. It is the wrong share to apply to flooded storms alone.

### Concrete-to-Abstract Model

#### Push 1,000 storms through the tree

First split the storms by flooding. Then split **each group separately** by power failure.

```mermaid
flowchart LR
    S["1,000 storms"] -->|"flood 20%"| F["200 flooded"]
    S -->|"dry 80%"| D["800 dry"]
    F -->|"fails 60%"| L1["120: flood, power fails"]
    F -->|"holds 40%"| L2["80: flood, power holds"]
    D -->|"fails 15%"| L3["120: dry, power fails"]
    D -->|"holds 85%"| L4["680: dry, power holds"]
```

#### Rule 1: multiply along a path

To reach the top leaf, a storm must pass two filters. The first keeps 20% of all storms. The second keeps 60% **of what survived the first**.

$$
1{,}000 \times 0.20 \times 0.60 = 120
$$

A share of a share is a multiplication. So the chance of that path is $0.20 \times 0.60 = 0.12$.

#### Rule 2: add across paths

"Power fails" happens on two leaves: the flooded one and the dry one. No storm can be on both, so you can add them without counting any storm twice.

$$
120 + 120 = 240 \text{ storms, or } 24\%
$$

#### The invariant

An **invariant** is something that must stay true every time. Here, every case lands on exactly one leaf:

$$
120 + 80 + 120 + 680 = 1{,}000
$$

If your leaves do not total your starting count (or their chances do not total 1), the tree has an error. A correct total does not prove the branch chances are right.

#### Independence versus dependence

Two events are **independent** if learning whether one happened leaves the chance of the other unchanged. They are **dependent** if it changes that chance.

The test is to compare the matching branches of the second split:

| Station | Chance power fails | Verdict |
| --- | --- | --- |
| Real station: flooded vs. dry | 60% vs. 15% | Dependent |
| Imagined station: flooded vs. dry | 24% vs. 24% | Independent |

In the picture below, width is the share of storms that flood or stay dry. Height is the share **within that column** that loses power. Each filled area is therefore width times height, which is Rule 1 drawn as a rectangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" font-family="sans-serif" font-size="13">  
 <title>Dependent and independent events as areas (svg_diagram)</title>  
 <rect x="0" y="0" width="640" height="310" fill="`#ffffff`" />  
 <text x="160" y="28" text-anchor="middle" fill="`#111111`" font-weight="bold">Dependent (svg_diagram)</text>  
 <text x="480" y="28" text-anchor="middle" fill="`#111111`" font-weight="bold">Independent (svg_diagram)</text>  
 <rect x="30" y="50" width="52" height="120" fill="`#f2a65a`" />  
 <rect x="82" y="50" width="208" height="30" fill="`#f2a65a`" />  
 <rect x="30" y="50" width="260" height="200" fill="none" stroke="`#111111`" />  
 <line x1="82" y1="50" x2="82" y2="250" stroke="`#111111`" />  
 <line x1="30" y1="170" x2="82" y2="170" stroke="`#111111`" />  
 <line x1="82" y1="80" x2="290" y2="80" stroke="`#111111`" />  
 <text x="56" y="115" text-anchor="middle" fill="`#111111`">120</text>  
 <text x="56" y="215" text-anchor="middle" fill="`#111111`">80</text>  
 <text x="186" y="70" text-anchor="middle" fill="`#111111`">120</text>  
 <text x="186" y="170" text-anchor="middle" fill="`#111111`">680</text>  
 <rect x="350" y="50" width="260" height="48" fill="`#f2a65a`" />  
 <rect x="350" y="50" width="260" height="200" fill="none" stroke="`#111111`" />  
 <line x1="402" y1="50" x2="402" y2="250" stroke="`#111111`" />  
 <line x1="350" y1="98" x2="610" y2="98" stroke="`#111111`" />  
 <text x="376" y="79" text-anchor="middle" fill="`#111111`">48</text>  
 <text x="376" y="180" text-anchor="middle" fill="`#111111`">152</text>  
 <text x="506" y="79" text-anchor="middle" fill="`#111111`">192</text>  
 <text x="506" y="180" text-anchor="middle" fill="`#111111`">608</text>  
 <text x="56" y="268" text-anchor="middle" fill="`#111111`">flood 200</text>  
 <text x="186" y="268" text-anchor="middle" fill="`#111111`">dry 800</text>  
 <text x="376" y="268" text-anchor="middle" fill="`#111111`">flood 200</text>  
 <text x="506" y="268" text-anchor="middle" fill="`#111111`">dry 800</text>  
 <rect x="250" y="286" width="14" height="14" fill="`#f2a65a`" stroke="`#111111`" />  
 <text x="272" y="298" fill="`#111111`">power fails</text>  
</svg>

Both pictures have 200 floods and 240 power failures. Only the **overlap** differs: 120 versus 48. Knowing the two overall figures is not enough to know how often they happen together.

#### The same tree in code

```python
import random

both = 0
failures = 0

for i in range(1000):
    flood = random.random() < 0.20
    if flood:
        fails = random.random() < 0.60
    else:
        fails = random.random() < 0.15

    if fails:
        failures = failures + 1
        if flood:
            both = both + 1

print(both, failures)
```

The dependence lives in the if/else: the second draw uses a different chance on each side. Expect results near 120 and 240, though rarely exactly those. The long-run proportions settle toward 12% and 24%.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a software release

A team's releases include a database change 30% of the time. Releases with a change fail 20% of the time. Releases without one fail 5% of the time. How often does a release both include a change and fail?

| Step | Work | Why this step |
| --- | --- | --- |
| 1. Start with cases | 1,000 releases | Counts keep each share attached to its group |
| 2. First split | 300 change, 700 no change | The failure chance depends on this, so split on it first |
| 3. Multiply along | $300 \times 0.20 = 60$ and $700 \times 0.05 = 35$ | 20% applies only to the 300, and 5% only to the 700 |
| 4. Add across | $60 + 35 = 95$ fail, or 9.5% | A release is in only one of the two groups |
| 5. Test dependence | 20% vs. 5% | The chances differ, so the events are dependent |
| 6. Read off "both" | 60 of 1,000, or 6% | This is one path, already computed |

Multiplying the two overall chances gives $0.30 \times 0.095 = 2.85\%$. The real figure is 6%, more than twice as large.

#### Your turn

> [!question] Faded step: a late shipment  
> A typhoon disrupts 15% of delivery weeks. A shipment is late 40% of the time in typhoon weeks and 8% of the time otherwise.
>
> Out of 1,000 weeks:
>
> 1. Typhoon weeks = 150. Other weeks = 850.
> 2. Late in typhoon weeks = $150 \times 0.40 = 60$.
> 3. Late in other weeks = ____
> 4. Late overall = ____
> 5. Independent or dependent, and why?

> [!check]- Answer & Why  
> 3. $850 \times 0.08 = 68$. The 8% applies only to weeks without a typhoon.  
> 4. $60 + 68 = 128$, or 12.8%. These are two separate leaves, so they add.  
> 5. **Dependent**, because the chance of lateness is 40% with a typhoon and 8% without.
>
> Check the leaves: $60 + 90 + 68 + 782 = 1{,}000$.

#### Misconception repair

> **Tempting belief:** "The chance of two events both happening is always the product of their separate chances."

This holds **only when the events are independent**. The rule that works in both situations is:

$$
\text{chance of A and B} = \text{chance of A} \times \text{chance of B after A has happened}
$$

"After" here means "among the cases where A happened." It does not require A to come first in time.

Consider two pumps that each fail in 5% of storms. A memo multiplies $0.05 \times 0.05$ and reports 2.5 double failures per 1,000 storms. But the pumps share one room. When the first has failed, the second fails 80% of the time, perhaps because the room is underwater. The real figure is $0.05 \times 0.80 = 0.04$, or **40 per 1,000**. That is 16 times the memo's number.

A similar trap applies to adding. "Flood **or** power failure" is not $200 + 240 = 440$ storms, because the 120 storms with both would be counted twice. Add the separate leaves instead: $120 + 80 + 120 = 320$.

Dependence also does not prove that one event causes the other. A shared cause, such as one storm hitting two things, can link them.

### Exit Check (Production & Transfer)

> [!question] 1. Explain it  
> Without quoting the rules, explain to a colleague why we multiply along a path but add across leaves.

> [!check]- Answer & Why  
> Moving along a path **narrows** the group. Each branch keeps a share of the cases that reached it, and a share of a share is a product.
>
> Combining leaves **gathers** separate groups. No case sits on two leaves, so their counts can be added safely.

> [!question] 2. Audit a memo  
> A memo says: "Each of two levees fails in 10% of severe floods, so both fail in only 1%."
>
> An engineer adds these assumptions:
>
> - The river reaches an extreme level in 20% of severe floods.
> - At an extreme level, each levee fails 40% of the time.
> - Otherwise, each fails 2.5% of the time.
> - At any given river level, one levee failing does not change the other's chance.
>
> Use 10,000 floods. How often do both fail? Are the two failures independent across all severe floods?

> [!check]- Answer & Why
>
| River level | Floods | Levee A fails | Both fail |
| --- | --- | --- | --- |
| Extreme | 2,000 | 800 | $800 \times 0.40 = 320$ |
| Not extreme | 8,000 | 200 | $200 \times 0.025 = 5$ |
| **Total** | **10,000** | **1,000** | **325** |
>
> Both fail in **3.25%** of severe floods, over three times the memo's 1%. Each levee still fails 10% overall, so the memo's individual figures were correct.
>
> The failures are **dependent overall**. Among the 1,000 floods where A fails, B fails in 325, or 32.5%. Among the 9,000 where A holds, B fails in 675, or 7.5%.
>
> Why: A's failure is a clue that the river is probably extreme, which makes B's failure more likely. Two things can be independent at each river level and still be dependent when the levels are mixed.

### Retention Anchors

**Core primitives**

- **Along a path:** multiply, using each branch's chance *given how you got there*.
- **Across paths:** add the leaves that count as your event.
- **Independent:** the chance of B is the same whether or not A happened.

**Causal edges**

- Each split takes a share of a group, so chances multiply.
- Each case lands on one leaf, so separate leaf counts add.
- A shared cause can make two failures arrive together far more often than a simple product suggests.

**Boundary conditions**

- Multiply the two overall chances only when you have a reason to believe the events are independent.
- In recorded data, two shares rarely match exactly, so a tiny gap alone does not establish dependence.
- The tree's arithmetic cannot repair bad branch chances. Under deep uncertainty, treat them as stated degrees of belief and consider model error.

**Question to ask any risk memo:** "What could make both of these happen at once?"
