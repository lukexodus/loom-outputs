## Why Hire One More Worker?

### Advance Organizer

You are in **Work, Wages, and Platform Labor**. This unit asks how many people a business will hire when the pay per hour is already set.

You need two earlier ideas:

- **Deciding at the margin:** keep going while the benefit of *one more* covers its cost.
- **Ranked willingness to pay:** buyers can be lined up from the highest value to the lowest.

Here the "buyer" is an employer, and what it values is **one more hour of someone's work**. The next unit turns to the worker's side.

---

> [!question] Entry Prediction  
> A kitchen packs meal boxes for a delivery app. It keeps $5 per box after paying for food and packaging, and packers earn $25 an hour.
>
> Four packers produce 36 boxes an hour, an average of 9 each. A fifth, **equally skilled and hardworking**, would raise the total to 40.
>
> Should the owner hire the fifth? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **No.** The fifth hire adds only 4 boxes (40 − 36), worth 4 × $5 = $20, and costs $25. Hiring would lose $5 every hour.
>
> The tempting answer uses the average: 9 boxes × $5 = $45, well above $25. But the owner is not buying an average worker's output. The decision changes only what gets **added**.

---

### Concrete-to-Abstract Model

#### Step 1: The kitchen (concrete)

The kitchen has one counter and two sealing machines. For now, these **stay fixed**. Only the number of packers changes. (All numbers are invented for illustration and are per hour.)

With few packers, each has room to work. With more, they can still help by folding and labeling, but they also wait for turns at the machines.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Side-by-side kitchens with identical equipment; two packers work freely on the left, five crowd and wait on the right.](Attachments/ch05_it01_v1.jpg)
*More packers, same equipment: each newcomer has less to work with.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

The picture shows the **same two machines** shared by more people. The newcomers are not worse workers. They join a more crowded kitchen.

#### Step 2: The table (representational)

**Marginal product** is the extra output from adding one more worker.

| Packers | Total boxes | Marginal product (extra boxes) |
| --- | --- | --- |
| 0 | 0 | — |
| 1 | 12 | 12 |
| 2 | 22 | 10 |
| 3 | 30 | 8 |
| 4 | 36 | 6 |
| 5 | 40 | 4 |
| 6 | 42 | 2 |

Total output keeps rising, but each step up is smaller. This is **diminishing marginal product**: when other things such as space and machines are held fixed, adding workers eventually adds less and less output per new worker.

"Eventually" matters. In some workplaces the second or third worker adds *more* than the first, through teamwork, before the decline starts.

#### Step 3: Turn boxes into money (abstract)

The owner pays in dollars, so boxes must be converted into dollars. The **marginal revenue product** (MRP) is the extra money the firm takes in from one more worker.

This kitchen is a **price taker**: it is too small to change the price of a box or the going wage. Every extra box brings in the same $5, so:

$$
MRP = \text{marginal product} \times \text{price per box}
$$

Here "price per box" means the $5 the kitchen keeps after food and packaging.

```mermaid
flowchart TD
    A["Space and machines stay fixed"] --> B["Each added worker adds fewer units"]
    B --> C["Multiply extra units by price per unit"]
    C --> D["MRP falls as workers are added"]
    D --> E{"Is the next worker's MRP at least the wage?"}
    W["Going wage"] --> E
    E -->|Yes| F["Hire, then check the next one"]
    E -->|No| G["Stop hiring"]
    F --> E
```

**The invariant (what always holds in this model): the hiring rule.**

> Hire the next worker while their MRP is at least the wage. Stop before the first worker whose MRP is below it.

When MRP exactly equals the wage, the firm gains and loses nothing on that hire. This course counts that worker as hired.

This is the "one more trip" rule again: MRP is the marginal benefit, and the wage is the marginal cost.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the meal-box kitchen at a $25 wage

**1. Find each marginal product.** Subtract the previous total from the new total. *Why:* the decision is about what one more person changes.

**2. Multiply by $5.** *Why:* boxes and wages cannot be compared until both are in dollars.

**3. Compare each MRP with $25.** *Why:* a hire is worthwhile only if it brings in at least what it costs.

| Worker | Marginal product | MRP | Wage | Hourly gain from this hire | Hire? |
| --- | --- | --- | --- | --- | --- |
| 1st | 12 | $60 | $25 | +$35 | Yes |
| 2nd | 10 | $50 | $25 | +$25 | Yes |
| 3rd | 8 | $40 | $25 | +$15 | Yes |
| 4th | 6 | $30 | $25 | +$5 | Yes |
| 5th | 4 | $20 | $25 | −$5 | **No** |
| 6th | 2 | $10 | $25 | −$15 | No |

**4. Answer: hire 4.**

**5. Check.** Adding the gains for the first four gives $80. Directly: 36 boxes × $5 = $180, minus 4 × $25 = $100, leaves $80. Stopping at three gives $75, and going to five also gives $75.

The rent and the machines are not in this comparison. They are the same whether the kitchen hires four or five, so they do not change the choice of how many to hire in this hour.

#### Faded example: your turn

> [!question] Finish the table  
> A parcel-sorting station keeps $3 per parcel and can hire sorters at $20 an hour. Its equipment is fixed.
>
| Sorters | Total parcels | Marginal product | MRP |
| --- | --- | --- | --- |
| 1 | 14 | 14 | $42 |
| 2 | 26 | 12 | $36 |
| 3 | 36 | 10 | $30 |
| 4 | 44 | ? | ? |
| 5 | 50 | ? | ? |
| 6 | 54 | ? | ? |
>
> How many sorters does the station hire? Why not one more?

> [!check]- Answer & Why
>
| Sorters | Marginal product | MRP | Compared with $20 |
| --- | --- | --- | --- |
| 4 | 8 | $24 | Hire |
| 5 | 6 | $18 | Do not hire |
| 6 | 4 | $12 | Do not hire |
>
> **Hire 4.** The fifth sorter adds $18 and costs $20, a loss of $2 an hour.
>
> If you chose 5 or 6, check whether you used the average. With five sorters the average is 10 parcels, or $30, which looks profitable but hides the $18 addition. "Output is still rising" is also not enough: the added output must cover the wage.

#### Misconception repair: "Important or hard jobs must be worth more pay"

The claim sounds fair: a job that is difficult and essential should be worth a lot to the employer. **As a rule for what an employer will pay for one more worker, this is wrong.**

Suppose cleaning the sealing machines is hot, hard work, and essential. The kitchen has four packers.

| Cleaner | Effect on boxes per hour | MRP at $5 |
| --- | --- | --- |
| 1st | Output goes from 20 to 36 | $80 |
| 2nd | Output goes from 36 to 37 | $5 |

Both cleaners do the same job, with the same difficulty and importance. Yet the second is worth far less to the kitchen, because the machines are already being kept running. At a $25 wage it hires exactly one.

So separate two questions:

- **How much does this kind of work matter in total?** Possibly enormously.
- **What does one more worker add, given how many are already there?** This is what drives the hiring decision.

Difficulty can affect how much pay a person is willing to accept. That is the worker's side, and it does not by itself raise what one more worker brings in. This unit also takes the wage as given; it does not explain where the wage comes from.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain why a kitchen might refuse to hire a packer who is just as good as those it already has, even though that packer would increase total output.

> [!check]- Answer & Why  
> A strong answer links these steps: **fixed space and machines** mean the newcomer adds fewer boxes than earlier hires did; those extra boxes, times the money kept per box, give the newcomer's **MRP**; if that MRP is **below the wage**, hiring lowers the kitchen's gain.
>
> The reason is the position being filled, not the person's quality. With identical packers, any one of them could be "the fifth."

> [!question] Transfer: a new city charge  
> The city adds a $1 charge on every meal box. The kitchen pays it and, as a price taker, cannot raise its price. Use the original meal-box table.
>
> 1. At a $25 wage, how many packers does it hire now, and how many boxes does it pack?
> 2. What would happen to hiring if the wage were $22 instead?
> 3. Why would "4 boxes short of nothing changes" be the wrong lesson to draw from either case? State what the charge changes first, and what may change next.

> [!check]- Answer & Why  
> The kitchen now keeps $4 per box, so the MRPs are **$48, $40, $32, $24, $16, $8**.
>
> **1. At $25: hire 3 and pack 30 boxes.** The fourth packer now adds $24, just under the wage. The first-order effect is that each box earns $1 less. The second-order effect is that hiring and output fall. A forecast assuming 36 boxes would expect $36 an hour from the charge, but only $30 is collected.
>
> **2. At $22: still hire 4.** Before the charge, the fourth packer's $30 covered the wage and the fifth's $20 did not. After it, $24 still covers the wage. The kitchen earns $36 less per hour, but hiring does not move.
>
> **3.** A lower amount kept per box always lowers MRP. Whether the number hired changes depends on whether some worker's MRP **crosses below the wage**. Recompute the margin before concluding either "jobs will fall" or "nothing will happen."

---

### Retention Anchors

**Core primitives**

- **Marginal product:** extra output from one more worker.
- **Diminishing marginal product:** with other things fixed, that extra output eventually shrinks.
- **Marginal revenue product:** extra money taken in from one more worker. For a price taker, it is marginal product × price per unit.
- **Hiring rule:** hire while MRP is at least the wage.

**Causal edges**

- Fixed equipment → later workers eventually add less → MRP falls.
- Higher wage → fewer workers pass the test, or the number stays the same.
- Lower money kept per unit → every MRP falls → hiring may fall.

**Boundary conditions**

- **Averages mislead.** Compare the *next* worker's MRP with the wage.
- **Rising stretch:** if marginal product rises before it falls, do not stop at an early low value. Compare the total gain at each staffing level, including hiring nobody.
- **Market power:** if selling more requires cutting the price, use marginal revenue, not price, to value the extra units.
- **Fixed equipment:** buying another sealing machine would change the whole table, so it must be recalculated.
