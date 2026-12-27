## Paying for Performance

### Advance Organizer

In *Why Hire One More Worker?*, a firm kept hiring while the extra worker brought in at least as much revenue as the wage. That tells the firm **how many** people to hire. It does not tell us **what those people will do** once hired.

That depends partly on the **pay rule**, meaning the formula that turns what a worker does into money.

| Question | Where it sits |
| --- | --- |
| How many workers should the firm hire? | Earlier in this chapter |
| What will each worker do more of, and less of? | **This unit** |
| How does this play out for platform riders? | Next unit |

From *One More Trip*, you already have the key tool: a person continues an activity while its extra benefit **to them** covers its extra cost **to them**.

> [!question] Entry Prediction  
> A shop stops paying its delivery riders $12 per hour and pays $3 per delivery instead. Riders now complete more deliveries each hour.
>
> Has performance improved? Choose **yes**, **no**, or **cannot tell**, and name one thing you would check.

> [!check]- Answer & Why  
> **Cannot tell.** The delivery count rose, but the shop also cares about food arriving intact and riders not crashing. The new rule pays for the count and pays nothing extra for care. Whether the gain in deliveries outweighs the loss in care depends on the numbers.

---

### Intuition to Formalism

#### Concrete: the rider's hour

A rider can work at one of three speeds. All numbers here are invented for illustration.

<!-- tapestry-visual:start id=ch05.it06.v1 -->
![A rider on a motorbike with a tally counter linked to a delivered parcel, while the food box, a pedestrian and the helmet are marked as uncounted.](Attachments/ch05_it06_v1.jpg)
*The pay counter clicks for a delivery. It does not click for how the delivery was made.*
<!-- tapestry-visual:end id=ch05.it06.v1 -->

In the picture, the pay counter registers only the finished delivery. The other labelled things matter, but they do not move the counter.

#### Representational: one table, three pay rules

Each delivery creates $5 of value for the shop and customers, before subtracting any harm.

| Per hour | Careful | Brisk | Rushing |
| --- | --- | --- | --- |
| Deliveries | 4 | 5 | 6 |
| Value of deliveries | $20 | $25 | $30 |
| Rider's own cost (effort, own danger) | $2 | $4 | $6.50 |
| Harm to others (spoiled food, danger to bystanders) | $1 | $3 | $9 |
| **Total net value** (value minus both costs) | $17 | **$18** | $14.50 |

Pay does not appear in the total. It moves money from the shop to the rider without creating or destroying value.

**Worked Example 1: predict the speed**

*Step 1. Hourly pay of $12.* Speeding up earns $0 extra but costs the rider more. The rider stays **Careful**. Total net value is $17.

*Step 2. Piece rate of $3 per delivery.* Compare each step up:

| Step | Extra pay | Extra own cost | Take it? |
| --- | --- | --- | --- |
| Careful → Brisk | $3 | $2 | Yes |
| Brisk → Rushing | $3 | $2.50 | Yes |

The rider goes to **Rushing**. Deliveries rise by 50%, yet total net value falls to $14.50.

*Step 3. Find the cause.* The last step adds $5 of delivery value, $2.50 of rider cost and $6 of harm to others: $5 - 2.50 - 6 = -3.50$. The rider takes it because the $6 is not part of the rider's comparison.

*Step 4. Try a weaker piece rate of $2.20.* The first step pays $2.20 against a cost of $2, so the rider takes it. The second pays $2.20 against a cost of $2.50, so the rider stops. The result is **Brisk**, the best of the three.

The rider must still be willing to take the job. The shop can add a flat **base pay** per hour, say $4. This raises take-home pay without changing the extra pay for one more delivery.

#### Naming the pieces

- **Principal:** the person who wants a job done and pays for it (the shop).
- **Agent:** the person who does the job and makes the moment-to-moment choices (the rider).
- **Principal–agent problem:** the agent's best choice for themselves differs from what the principal wants, because the pay rule does not make the agent feel all the consequences.
- **Hourly pay:** payment for time. One more unit of output adds no pay right away.
- **Piece rate:** payment for each unit of output. One more counted unit adds pay.

#### Abstract: the invariant rule

The agent continues while:

$$
\text{extra benefit to the agent} \ge \text{extra cost to the agent}
$$

Total net value rises only while:

$$
\text{extra value to everyone} \ge \text{extra cost to everyone}
$$

When these two tests give different answers, expect the agent to **over-do** or **under-do** something.

```mermaid
flowchart LR
    P["Principal wants valuable, safe delivery"] --> R["Pay rule counts deliveries"]
    R --> A["Agent weighs own extra pay against own extra cost"]
    A --> O["Over-done: speed"]
    A --> U["Under-done: care and safety"]
    O --> H["Harm lands partly on other people"]
    U --> H
    H --> V["Count rises while total value can fall"]
```

---

### First-Principles Mechanism & Misconceptions

#### When one job has several tasks

Most jobs are bundles of tasks that compete for the same time and attention. Time spent on one has an **opportunity cost**: whatever else could have been done with it.

A **multitasking distortion** happens when pay rewards some tasks more than others, and effort drains from the weakly rewarded tasks toward the strongly rewarded ones, even though both matter.

**Worked Example 2: the phone repairer**

A technician works 8 hours (480 minutes) and earns $10 per phone. A repair takes 40 minutes, and testing it takes 20 more. Each working repair is worth $30, and each failure costs the shop and customer $150. The technician does not pay for failures.

| Step | Test every phone | Skip testing |
| --- | --- | --- |
| 1. Phones per shift | $480/60 = 8$ | $480/40 = 12$ |
| 2. Technician's pay | $80 | $120 |
| 3. Long-run failure rate | 2 in 100 | 10 in 100 |
| 4. Average failures per shift | 0.16 | 1.2 |
| 5. Average failure cost | $24 | $180 |
| 6. Value minus failure cost | $240 - 24 = \$216$ | $360 - 180 = \$180$ |

**Why:** under the piece rate, each test has a price the technician can feel, which is the pay from the next phone. Its benefit goes mostly to other people. So testing is **under-done**, even by a technician who is not careless by nature.

#### Faded Example: the call centre

> [!question] Complete the analysis  
> An agent works 480 minutes and earns $1 per call. Each call handled is worth $3. Each callback costs the firm and customer $4.
>
|  | Quick | Thorough |
| --- | --- | --- |
| Minutes per call | 4 | 6 |
| Share needing a callback | 30% | 5% |
>
> 1. Which style pays the agent more?
> 2. Which style creates more net value (ignore pay)?
> 3. Now each callback returns to the same agent, takes 12 unpaid minutes, and comes out of the same shift. Which style pays more?

> [!check]- Answer & Why
>
> 1. **Quick:** 120 calls pay $120, against 80 calls and $80.
> 2. **Thorough:** $80 \times 3 - 4 \times 4 = \$224$. Quick gives $120 \times 3 - 36 \times 4 = \$216$.
> 3. **Thorough.** On average, a quick call now uses $4 + 0.30 \times 12 = 7.6$ minutes, giving about 63 paid calls. A thorough call uses $6 + 0.05 \times 12 = 6.6$ minutes, giving about 73.
>
> **Why it flips:** the agent now bears a cost of poor work, in lost paying time. The penalty has to be large enough to change the comparison.

#### Misconception: "Stronger incentives always improve performance"

**Predict.** In the rider example, is $3 per delivery better for total value than $2.20, since it motivates more?

**Refute.** No. At $2.20 the rider chooses Brisk ($18 of net value). At $3 the rider chooses Rushing ($14.50). The stronger incentive produces more deliveries and less value.

**Repair.** A stronger incentive produces a stronger response **toward whatever it counts**. That helps when the count matches what you value, and can hurt when it leaves something important out.

#### Boundary conditions: when piece rates work well

The opposite claim, "piece rates always backfire," is also wrong. Economist Edward Lazear studied Safelite, a US windshield installer that moved from hourly pay to piece rates. Output per worker rose by roughly 44%, partly from greater effort and partly from changes in who worked there. Installations were easy to count, and installers had to redo their own faulty work.

A piece rate is more likely to work when:

- the counted output captures most of what matters;
- poor quality can be traced to the worker, who bears some of its cost;
- going faster takes little away from other valuable tasks.

It also has a cost for workers: pay swings with slow days, weather and broken equipment they may not control.

Hourly pay is no cure. It weakens the reward for rushing, but also the direct reward for producing more. Workers may still work hard out of pride or to keep the job.

#### A four-question diagnosis

1. **Count:** what exactly raises pay?
2. **Care:** what else does the principal value?
3. **Compete:** which of those things uses the same time or effort?
4. **Cost:** who bears the damage if they slip?

The **first-order effect** is usually more of the counted thing. The **second-order effect** is what gets squeezed to produce it.

---

### Contrasting Cases

| Case | Pay or target rewards | Likely over-done | Likely under-done | Diagnosis |
| --- | --- | --- | --- | --- |
| Windshield installer who redoes own faults | Each installation | Little, if faults are traced | Little, if faults are traced | Piece rate fits reasonably well |
| Bank staff with account-opening targets | Accounts opened | Sales pressure, unwanted accounts | Honest advice | Severe distortion |
| Teacher bonus based on one test | Test scores | Test drilling | Untested skills | Multitasking distortion |
| **Non-example:** picker of oranges for juice, paid per kilo, where bruising does no harm | Kilos picked | Not evident | Not evident | Faster picking sacrifices nothing the buyer values here |

The bank case has a real counterpart: in 2016, Wells Fargo paid $185 million in penalties after staff under heavy sales targets opened accounts customers had not authorised.

The non-example matters. Paying per unit is **not automatically** a distortion. You need a valued thing that the rule neglects or pushes aside.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a worker paid per unit may neglect quality even if the employer clearly wants it.

> [!check]- Answer & Why  
> Extra units raise the worker's pay, while extra care uses time that could have produced more units. If the worker bears little of the cost of poor quality, the comparison at the margin favours speed. Wanting quality does not change the comparison unless something in the worker's benefits or costs changes.

> [!question] 2. Discrimination  
> Which case shows a principal–agent problem with a multitasking distortion?
>
> - **A.** A baker who owns her shop bakes faster and accepts some burnt loaves, bearing all the lost sales herself.
> - **B.** A hired baker paid per loaf skips cleaning the equipment, which the owner values.
> - **C.** A hired baker makes fewer loaves because the oven is broken.

> [!check]- Answer & Why  
> **B.** One person chooses, another bears much of the consequence, and unpaid cleaning competes with paid baking.
>
> **A** is a trade-off, but the chooser bears the result herself, so there is no principal–agent gap. **C** is a limit on what can be produced, not a response to the pay rule.

> [!question] 3. Novel transfer  
> A hotel changes housekeepers from hourly pay to pay per room cleaned. Predict what is over-done and under-done, give one second-order effect, and propose one change to the rule.

> [!check]- Answer & Why  
> **Over-done:** speed and rooms completed. **Under-done:** hidden corners, restocking, careful handling, and helping guests.
>
> **Second-order effect:** more complaints or re-cleaning, or more injuries from rushing.
>
> **Possible change:** have the same housekeeper redo failed rooms, or combine base pay with a smaller per-room rate. The first makes poor work costly to the agent. The second weakens the pull toward speed. Either has costs: checking rooms takes effort, and a low per-room rate may slow work too much.

> [!question] 4. Spiral link: one more delivery  
> The rider earns $4 base plus $2.20 per delivery. The base rises to $6. In this model, with the rider's costs unchanged, does the chosen speed change?

> [!check]- Answer & Why  
> **No.** The rider still gets $2.20 for one more delivery and faces the same extra costs, so Brisk remains the choice. The base changes total income and may affect whether the rider takes the job. Outside this simple model, higher income could also change how hard someone wants to work (the income effect).

> [!question] 5. Spiral link: a surprising market rule  
> A binding rent cap leaves a landlord with a queue of willing tenants. How is weaker maintenance similar to the rider's weaker care?

> [!check]- Answer & Why  
> In both cases, a valued quality earns the chooser little extra. The landlord can fill the apartment without repairing as much, and the rider earns nothing extra for gentle handling. A rule aimed at one number can shift behaviour along another. As in the surprising markets that opened the course, trace who responds after the first effect. A lower posted rent can come with lower quality.

---

### Retention Anchors

**Primitives**

- **Principal–agent problem:** the one choosing does not feel all that the one paying cares about.
- **Hourly pay** rewards time. **Piece rate** rewards counted output.
- **Multitasking distortion:** rewarded tasks crowd out valuable, weakly rewarded ones.

**Causal edges**

- Pay per unit → higher gain from one more unit → more counted output.
- Shared time or effort → more counted output can mean less care.
- Agent bears the cost of poor work → stronger reason to take care.
- Base pay changes take-home pay; the per-unit rate changes the reward for one more unit.

**Refuted misconceptions**

- "Stronger incentives always improve performance." They strengthen the pull toward what is counted.
- "More output proves the pay rule worked." Also count what was lost.
- "Piece rates always backfire." They can work well when output is measurable and quality is protected.

**One line to keep:** ask what the pay counts, then ask what gets sacrificed to raise that count.
