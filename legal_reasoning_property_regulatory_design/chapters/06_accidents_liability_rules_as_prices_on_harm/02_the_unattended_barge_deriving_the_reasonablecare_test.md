## The Unattended Barge: Deriving the Reasonable-Care Test

### Advance Organizer

**Goal.** By the end, you can take a list of possible safety steps, work out which ones reasonable care requires, and explain why, using only multiplication and subtraction.

**What you already have**

- **Negligence** (a wrong based on carelessness) needs a duty to take care, a breach of that duty, causation and harm.
- **Expected loss** is chance × size, built from a tally of many similar cases, as with the broken parcels.
- **Incentives at the margin** means a person weighs what the *next* choice costs against what it saves, as with the ticket and the garage.

**When this procedure applies.** Use it on the **breach** question: someone could have done more to prevent harm, and you must decide whether the law should have expected it. It does not by itself settle duty or causation.

> [!question] Entry Prediction  
> A barge (a flat cargo boat) is tied up in a busy harbor. Its owner keeps no attendant aboard. On an average day:
>
> - With no attendant, the expected harm is $1,000.
> - A daytime attendant costs $200 and cuts expected harm to $400.
> - A round-the-clock attendant costs $450 and cuts expected harm to $300.
>
> Someone argues: "Round-the-clock watch costs $450, far less than the $1,000 of harm at stake. So reasonable care requires it." Do you agree? Write down your answer and your reason.

> [!check]- Answer & Why  
> **No.** The argument credits the night hours with protection that the daytime attendant already provides.
>
> Start from the daytime watch. Adding nights costs $250 more ($450 − $200) and removes only $100 more harm ($400 − $300). That is paying $250 to save $100.
>
> The daytime watch is worth it. The night extension is not.

---

### Conceptual Why + Worked Example

#### The concrete case

*United States v. Carroll Towing Co.* was decided by a US federal appeals court in 1947, in an opinion by Judge Learned Hand. In January 1944 a barge called the *Anna C*, loaded with flour, broke loose in New York Harbor after others had readjusted the lines holding it. It drifted into a tanker (a ship that carries liquid cargo), whose propeller punched a hole below the barge's waterline. The barge later sank.

The barge's **bargee** (the attendant who was supposed to look after it) had been gone for about 21 hours. Had he been aboard, the leak could have been noticed and help called before the barge and cargo were lost.

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![A loaded barge with an empty attendant's cabin has broken from its mooring in a crowded winter harbor and is drifting toward a tanker's propeller.](Attachments/ch06_it02_v1.webp)
*An illustrative reconstruction, not a historical image: what would an attendant have cost, and what could he have saved?*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

The court asked whether the **barge owner** had been careless with its own barge by leaving it unattended. It held that, on these facts, the owner should have had the bargee aboard during daylight working hours. Short winter days, a crowded wartime harbor and barges being constantly moved all mattered. As a result, the owner could not push the whole of its sinking loss onto others.

#### Re-imagine the picture

Look at the **empty cabin**, the **parting line**, the **cargo** and the **propeller**. Then change one fact at a time.

| Change to the scene | What moves |
| --- | --- |
| Quiet canal with no passing traffic | Chance of harm falls |
| Cargo is costly machinery, not flour | Size of loss rises |
| Attendants are very scarce and expensive | Cost of the precaution rises |
| A cheap alarm can detect leaks | A new, cheaper precaution appears |

#### Naming the three quantities

- **B, the burden of precaution:** everything given up to take a safety step. This includes money, time, inconvenience and lost usefulness (the opportunity cost).
- **P, the probability:** the chance the harm happens.
- **L, the loss:** how large the harm is if it happens.

**P × L** is the **expected harm**. Judge Hand's insight, in symbols:

$$
B < P \times L \;\Rightarrow\; \text{reasonable care requires the precaution}
$$

In words: if preventing the harm costs less than the expected harm prevented, skipping the step is careless. Hand offered this as a way of thinking. The court did **not** put dollar figures on the *Anna C*.

#### Worked example: build the precaution table

The numbers below are **invented for teaching**. Take 1,000 comparable winter days, and a loss of $L = \$20{,}000$ each time a barge sinks.

**Step 1. List the levels of care, from least to most.**  
*Why:* "Was the owner careful?" is too vague. "Should the owner have gone one level higher?" can be answered.

**Step 2. For each level, record the daily cost and the number of sinkings per 1,000 days.**

**Step 3. Turn each tally into expected harm.** With no watch: $\frac{50}{1000} \times \$20{,}000 = \$1{,}000$ per day.

| Level | Care taken | Daily cost (B) | Sinkings per 1,000 days | Expected harm (P × L) |
| --- | --- | --- | --- | --- |
| 0 | No attendant | $0 | 50 | $1,000 |
| 1 | Daytime attendant | $200 | 20 | $400 |
| 2 | Attendant day and night | $450 | 15 | $300 |
| 3 | Two attendants and a standby tug | $2,000 | 5 | $100 |

**Step 4. Compare one step at a time.** Ask what the step *adds* in cost and what *additional* harm it removes.

| Step up | Extra cost | Extra harm removed | Required? |
| --- | --- | --- | --- |
| 0 → 1 | $200 | $600 | **Yes**, $200 < $600 |
| 1 → 2 | $250 | $100 | No |
| 2 → 3 | $1,550 | $200 | No |

**Conclusion:** reasonable care here is **Level 1**, the daytime attendant.

#### Why step-by-step is right

Each step is a separate purchase. A good purchase gives back more than it costs. A bad one should not be excused because an earlier purchase was a bargain.

You can check this by adding cost and expected harm at each level:

| Level | Cost + expected harm |
| --- | --- |
| 0 | $1,000 |
| 1 | **$600 (lowest)** |
| 2 | $750 |
| 3 | $2,100 |

Level 1 wastes the least overall, counting both safety spending and accidents.

This table also answers two common mistakes:

- **"Reasonable care means removing every risk."** At Level 1, barges still sink on 20 days in 1,000. Buying down that risk further costs more than it saves. A careful person can still have an accident.
- **"Compare total cost with total harm."** Level 2 costs $450 against $1,000 of starting harm, so it passes that test. Yet it is $150 worse than Level 1.

**Who bears the leftover risk?** If the owner takes Level 1 and harm still happens, there is no breach. Under this rule, that loss generally stays with whoever suffered it.

The step-by-step version is a sharpened form of Hand's test. His B and P × L are applied to each *extra* step.

```mermaid
flowchart TD
    A["List care levels, least to most"] --> B["Record cost and expected harm for each"]
    B --> C["Examine the next step up"]
    C --> D{"Extra cost less than extra harm removed?"}
    D -- "Yes" --> E["Step is required"]
    E --> F{"Another step?"}
    F -- "Yes" --> C
    F -- "No" --> G["Check: lowest cost plus expected harm"]
    D -- "No" --> G
```

---

### Faded Example

Return to the wet shop floor. It is a rainy day, and a serious fall costs $L = \$6{,}000$.

| Level | Care taken | Daily cost | Falls per 1,000 rainy days | Expected harm |
| --- | --- | --- | --- | --- |
| 0 | Nothing | $0 | 50 | $300 |
| 1 | Door mat | $20 | 30 | $180 |
| 2 | Mat and hourly mopping | $60 | 10 | ? |
| 3 | Mat and full-time floor attendant | $160 | 5 | ? |

**Step 0 → 1 (done for you):** extra cost is $20. Harm removed is $300 − $180 = $120. Since $20 < $120, the mat is required.

> [!question] Fill in the missing steps
>
> 1. Find the expected harm at Levels 2 and 3.
> 2. Test the step 1 → 2.
> 3. Test the step 2 → 3.
> 4. A lawyer says the attendant costs $160 and removes $270 of harm compared with doing nothing, so it is required. What went wrong?

> [!check]- Answer & Why
>
> 1. Level 2: $\frac{10}{1000} \times \$6{,}000 = \$60$. Level 3: $\frac{5}{1000} \times \$6{,}000 = \$30$.
> 2. Extra cost $40, extra harm removed $120. **Required**, because this purchase returns more than it costs.
> 3. Extra cost $100, extra harm removed $30. **Not required**.
> 4. The lawyer bundled all three steps. The large gains from the mat and the mopping hide the poor value of the attendant. Level 2 is reasonable care.
>
> **Check:** cost plus harm is $300, $200, **$120**, $190. Level 2 is lowest.

---

### Boundary Conditions & Failure Modes

#### 1. The numbers are estimates

In the barge table, the night watch removes 5 sinkings per 1,000 days. It becomes worthwhile when

$$
0.005 \times L > \$250 \quad\Rightarrow\quad L > \$50{,}000
$$

A costlier cargo can change the answer without any change in the rule. When estimates are shaky, find this **tipping point** and ask which side the facts fall on.

Use what could reasonably have been known **before** the accident. Hindsight makes the harm that did happen look more likely than it was.

#### 2. Some steps only work together

Stopping at the first "no" is safe when each further step buys less protection per dollar. It can fail otherwise. A leak alarm may be useless without someone to hear it. Test such steps **as a package**, then compare cost plus expected harm across all the options.

#### 3. The rule on paper may not bind in practice

A careless owner pays only for harm the carelessness caused. Here that is the $600 of expected harm a daytime attendant would have prevented. Suppose that harm falls on others, and let $q$ be the chance they actually make the owner pay.

The owner, looking only at money, is indifferent when $q \times \$600 = \$200$, so $q = \tfrac{1}{3}$. If $q = \tfrac14$, the expected bill is $150, which is cheaper than the $200 attendant. The law says "hire him," but the incentive says "don't."

#### 4. A stricter standard may not produce more care

Suppose a court demanded Level 3, and every owner who fell short always paid for the harm Level 3 would have prevented.

| Owner's choice | Care cost | Expected bill | Total |
| --- | --- | --- | --- |
| Level 0 | $0 | $900 | $900 |
| Level 1 | $200 | $300 | **$500** |
| Level 3 | $2,000 | $0 | $2,000 |

The owner still chooses Level 1. Behavior is unchanged, but the owner is now labeled careless and carries more of the risk.

#### 5. Not everything has a clean price

Injury and death are hard to put in dollars, and probabilities are often unknown. Judges and juries commonly weigh these factors by judgment, without a table. "Reasonable care" is an **open-ended standard**: it fits many situations but is less predictable than a bright-line rule. Hand himself declined to lay down a general rule about when a barge must be attended.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The leaning tree  
> A large tree on Rosa's land leans toward her neighbor's garage. A fall would cause $30,000 of damage. Yearly figures, with costs counting everything Rosa gives up, including lost shade:
>
| Care | Total yearly cost | Falls per 100 years |
| --- | --- | --- |
| Nothing | $0 | 8 |
| Inspection | $200 | 5 |
| Inspection and pruning | $700 | 1 |
| Removal | $2,000 | 0 |
>
> (a) What does reasonable care require?  
> (b) Rosa does that, and the tree falls anyway. Was she careless?

> [!check]- Answer & Why  
> Expected harm is $2,400, $1,500, $300 and $0.
>
| Step | Extra cost | Extra harm removed | Required? |
| --- | --- | --- | --- |
| Inspect | $200 | $900 | Yes |
| Add pruning | $500 | $1,200 | Yes |
| Remove tree | $1,300 | $300 | No |
>
> **(a)** Inspection and pruning. Removal reaches zero risk and is still not required. It also passes the misleading total test ($2,000 < $2,400), which is why you compare steps.
>
> **(b)** No. A 1-in-100 event can happen to a careful person. On this analysis there is no breach, so the loss generally stays with the neighbor.

> [!question] Problem 2 (transfer): The agency's overnight rule  
> An agency proposes: "Every warehouse storing customers' goods must have an attendant on the premises all night." An attendant costs $120 a night.
>
| Warehouse | Loss if damage occurs | Damaging nights per 1,000, without → with attendant |
| --- | --- | --- |
| Frozen fish | $40,000 | 20 → 5 |
| Bricks | $5,000 | 2 → 1 |
>
> (a) Is the attendant worth requiring at each warehouse?  
> (b) How would you redraft the rule?  
> (c) Name one way to sidestep the wording.  
> (d) Inspectors catch a missing attendant on 1 night in 50, and the fine is $1,000. Would a money-minded firm comply?

> [!check]- Answer & Why  
> **(a)** Fish: harm removed is $0.015 \times \$40{,}000 = \$600$, which exceeds $120, so yes. Bricks: $0.001 \times \$5{,}000 = \$5$, far below $120, so no.
>
> **(b)** The rule is **over-inclusive**: it catches brick warehouses, where it wastes $115 a night. One redraft applies it only to perishable goods above a stated value, a clearer trigger. Another requires "reasonable overnight precautions," which fits better (a cheap temperature alarm might qualify) but is harder to predict and enforce.
>
> **(c)** An attendant asleep in a parked car on the premises may meet the words while defeating the purpose. Requiring an awake attendant who checks the goods at set times narrows the gap, though someone must then verify the checks.
>
> **(d)** Not on these money terms. The expected fine is $\tfrac{1}{50} \times \$1{,}000 = \$20$, below the $120 cost. To tip the choice, the fine must exceed $6,000, or inspections must become more frequent.

---

### Retention Anchors

**Decision trigger.** When you hear "they could have done more," ask: *how much more would it cost, and how much more harm would it remove?*

**Procedure**

1. List the levels of care.
2. Find B and P × L for each.
3. Compare each extra step's cost with the extra harm it removes.
4. Check that your choice has the lowest cost plus expected harm.
5. Ask who bears the leftover risk and whether enforcement makes compliance pay.

**Invariants**

- A step is required only if its **extra** cost is less than the **extra** expected harm removed.
- Reasonable care can leave real risk behind.
- The table is judged on what was knowable before the accident.

**Error traps**

| Trap | Correction |
| --- | --- |
| "Any remaining risk proves carelessness" | Ask whether the next step was worth its cost |
| "Total cost is below total harm, so do it all" | Test each step or inseparable package |
| "The court requires it, so people will do it" | Compare the cost of care with the expected bill |
| "A tougher standard means safer conduct" | Check whether meeting it is worth it to the actor |
