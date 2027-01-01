## Chances that multiply, averages that steady

### Advance Organizer

**Where this sits:** Chapter 0 (the toolkit), unit 4 of 57. Chips are made through hundreds of steps in a row, and automated factory lines chain station after station. To judge a claim about either one, you need to know what a long chain does to a high success rate.

**Refresher (ch00.it02, percentages that compound):** each percentage change applies to whatever amount is there *now*, so repeated changes multiply instead of simply adding.

**Problem solved:** a pitch says, "Every step is 99% reliable." By the end of this unit you can say how many finished products that promises, and how much a few measurements can be trusted.

> [!question] Entry Prediction  
> A product goes through **100 steps**. Each step succeeds 99 times out of 100. A failed item is thrown out. You start **1,000** items. About how many finish all 100 steps?
>
> A) 990 B) 900 C) 370 D) 0
>
> Commit to one and say why before opening the answer.

> [!check]- Answer & Why  
> **C, about 370** (more precisely, 366).
>
> - **A** applies the 99% only once, but it applies at every step.
> - **B** is a reasonable sense that "some loss builds up", but it badly underestimates 100 rounds of loss.
> - **D** subtracts 1% of the *starting* 1,000 a hundred times. Each step can only remove 1% of the items *still there*.

### Concrete-to-Abstract Model

#### Concept 1: a chance is a count out of many

"This step has a 99% **chance** of success" means that over many similar tries, about **990 out of 1,000** succeed. The same number can be written three ways: 99%, 99 out of 100, or 0.99.

It does not promise that every batch of 1,000 gives exactly 990. It is what you expect on average.

#### A grounded case: three stations in a row

Picture a line with three stations, each passing 99 of 100 items that reach it. These numbers are illustrative, not data from a real factory.

```mermaid
flowchart LR
    S["Start: 1,000"] --> A["After step 1: 990"]
    A --> B["After step 2: about 980"]
    B --> C["After step 3: about 970"]
    S -. "10 lost" .-> X["Thrown out"]
    A -. "about 10 lost" .-> X
    B -. "about 10 lost" .-> X
    C --> D["After step 100: about 366"]
```

Step 2 never sees the 10 items lost at step 1. It takes 99% of **990**, which is 980.1.

#### Concept 2: independent chances multiply

Two steps are **independent** when the result of one does not change the chance of the other. If every step must succeed and the steps are independent, multiply:

$$
\text{expected survivors} = \text{start} \times p_1 \times p_2 \times \dots \times p_n
$$

Here $p_1$ is the chance for step 1, written as a decimal. When all $n$ steps share the same chance $p$, the exponent counts the repeats:

$$
\text{expected survivors} = \text{start} \times p^n
$$

| Steps at 99% each | Expected survivors out of 1,000 |
| --- | --- |
| 1 | 990 |
| 10 | about 904 |
| 50 | about 605 |
| 100 | about 366 |
| 500 | about 7 |

**Invariant (the rule that stays true):** adding a must-succeed step with a chance below 100% always lowers the share that gets all the way through.

#### When multiplying misleads

Suppose two cameras check for bad parts, and each misses 10 of every 100 bad ones. If their misses are independent, both miss the same part about $0.10 \times 0.10 = 0.01$ of the time, or 1 in 100.

But if the same dust blinds both cameras, they may miss the *same* parts. Then as many as 10 in 100 slip past both. A shared cause breaks independence.

This is also a warning about computer models of a factory, often sold as "digital twins". A model that assumes 99% and independence will repeat those assumptions back as a forecast. If the real line has a shared fault, the forecast can be confidently wrong.

#### Concept 3: average and spread

The **average** is the total divided by how many values there are. The **spread** is how widely the values scatter. A simple measure of spread is the **range**: largest minus smallest.

**A sensor case:** an oven is truly holding at 200 °C, but its temperature sensor is "noisy", meaning its readings jitter from one moment to the next.

| Group | Five readings (°C) | Average | Range |
| --- | --- | --- | --- |
| 1 | 196, 205, 199, 203, 197 | 200.0 | 9 |
| 2 | 202, 195, 198, 204, 198 | 199.4 | 9 |
| 3 | 201, 206, 197, 199, 201 | 200.8 | 9 |

Single readings run from 195 to 206, a range of **11**. The three averages run from 199.4 to 200.8, a range of only **1.4**.

Now suppose a controller switches the heater off whenever it sees more than 202 °C. Acting on single readings, it would switch off at 205 although the oven is fine. Acting on five-reading averages, it would leave the heater alone.

Two limits apply:

- Collecting five readings takes time, so the controller reacts later to a real change.
- Averaging steadies random scatter. It does **not** fix a sensor that always reads 4 degrees too high.

Counts scatter too. For the 100-step line, five batches of 1,000 might finish with 351, 378, 362, 384 and 355 items. Their average is 366, and their range is 33.

> [!question] Quick check  
> A line's last four batches finished with 372, 358, 369 and 365 items. What are the average and range? Does the 358 batch alone show that the line got worse?

> [!check]- Answer & Why  
> The average is $(372 + 358 + 369 + 365) / 4 = 1464 / 4 = 366$. The range is $372 - 358 = 14$.
>
> No. Batches scatter around the expected count even when nothing has changed. One slightly low batch fits inside ordinary scatter. A run of batches far below the usual spread would be a reason to investigate.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: a package built from several chips

Some products put several small chips, often called **chiplets**, into one protective case, called a **package**.

**Case:** four chiplets are attached one at a time. Each attachment succeeds 99 times out of 100. A final sealing step succeeds 98 times out of 100. Assume all five steps are independent, and any failure scraps the package. How many of 1,000 packages come out good?

| Action | Result | Why |
| --- | --- | --- |
| List what must succeed | 4 attachments and 1 seal | Missing one link overstates the result |
| Attach chiplet 1 | $1000 \times 0.99 = 990$ | 99% of those started |
| Attach chiplet 2 | $990 \times 0.99 = 980.1$ | 99% of the survivors only |
| Attach chiplet 3 | $980.1 \times 0.99 \approx 970.3$ | Keep decimals until the end |
| Attach chiplet 4 | $970.3 \times 0.99 \approx 960.6$ | Same rule again |
| Seal | $960.6 \times 0.98 \approx 941.4$ | This step has its own chance |

**Result:** about **941 good** and 59 scrapped.

**Trade-off:** with 8 chiplets instead of 4, the same method gives $1000 \times 0.99^8 \times 0.98 \approx 904$. More pieces add more links. Using chiplets can bring benefits too, which this calculation does not measure.

**A shortcut and its limit:** adding the failure rates $(1+1+1+1+2 = 6\%)$ predicts 940, close to 941. For 100 steps at 1% each, adding predicts 100% failure, yet about 366 items survive. Use multiplication.

#### Faded practice: the robot line

A vendor says, "Each of our 20 robot stations is 99.5% reliable, so the line is 99.5% reliable." Assume independent stations and no repairs.

> [!question] Complete the steps
>
> 1. The chance for one station as a decimal is **0.995**.
> 2. For 10 stations, $0.995^{10} \approx 0.951$, or about 951 out of 1,000.
> 3. Your turn: how many out of 1,000 pass all 20 stations?
> 4. Your turn: how many would pass if every station were improved to 99.9%?

> [!check]- Answer & Why  
> 3. $1000 \times 0.995^{20} \approx 905$. The second group of 10 stations takes about 95.1% of the 951 survivors. The vendor quoted one station's chance as the whole line's.  
> 4. $1000 \times 0.999^{20} \approx 980$. A small gain at each station matters because it is collected 20 times.

#### Misconception repair 1: "99% steps make a 99% process"

**Why it tempts:** every number in sight is 99.

**Repair:** 99% describes **one** step. The process needs *all* the steps. Ask, "How many must-succeed steps are there?" before accepting any line-wide claim.

The same question applies to automation pitches. "Fully automated" does not tell you the chance at each station, or whether a person could catch and repair a fault. Compare the counts for each design instead of assuming that more automation wins. Likewise, a smaller nanometer label on a chip roadmap tells you nothing by itself about these step chances.

#### Misconception repair 2: "After several failures, a success is due"

**Why it tempts:** we expect the average to "balance out" soon.

**Repair:** if tries are independent, a step does not remember. After three failures, the next try at a 99% step is still 99%. Over many later tries, the early failures matter less to the average because they are mixed with more results, not because extra successes arrive to repay them.

A streak can also be **evidence**. At a true 1% failure chance, three particular independent tries all fail with chance $0.01^3$, which is 1 in 1,000,000. If you see that, check whether something changed, such as a bent tool. In that case the next success may be *less* likely than before.

### Exit Check (Production & Transfer)

> [!question] A warehouse automation pitch  
> A robot fills an order using **30 picks** in a row. Each pick succeeds 99 times out of 100, one failed pick spoils the order, and picks are assumed independent.
>
> 1. The seller says orders are "99% reliable". How many of 1,000 orders do you expect to be correct? Explain the cause of the gap.
> 2. The last four orders failed. A manager says, "A good one is due." Respond.
> 3. A shelf scale weighs an item that is truly 500 g. It reads 498, 507, 501, 494 and 500 g. The robot rejects anything below 495 g. Compare acting on the fourth reading with acting on the average, and name one thing averaging cannot fix.

> [!check]- Answer & Why
>
> 1. $1000 \times 0.99^{30} \approx 740$ correct orders, so about 260 are spoiled. Each pick takes its 1% from the orders that survived earlier picks, and that happens 30 times.
> 2. Nothing is owed. If orders are independent, the next one still has about a 74% chance of success. Also, four failures in a row has a chance of about $0.26^4 \approx 0.005$, or 5 in 1,000, for any particular set of four. That is unusual enough to check for a shared cause, though across many orders such a streak will sometimes happen by luck.
> 3. The fourth reading, 494 g, would reject a correct item. The average is $2500 / 5 = 500$ g, so the item passes. The range of 13 g shows how much single readings scatter. Averaging cannot fix a scale that always reads too low or too high by the same amount.

### Retention Anchors

**Core primitives**

- **Chance:** a count expected out of many tries. 99% is about 990 of 1,000.
- **Independent:** one outcome does not change the chance of another.
- **Average:** total divided by number of values.
- **Range:** largest minus smallest.

**Causal edges**

- More must-succeed steps → fewer items finish.
- A higher chance at every step → the gain multiplies along the chain.
- Averaging more readings with independent random noise → averages usually scatter less.
- A shared cause → failures can happen together → simple multiplication can mislead.

**Boundary conditions**

- Multiply this way only when the steps are independent, or when each chance is measured *given that earlier steps succeeded*.
- The $p^n$ form needs the same chance at every step.
- Repairs, retries and backups change the chain, so count them separately.
- Expected counts are not guarantees for one batch.
- Averaging reduces random scatter, not a consistent offset.

**One line to carry forward:** count how many things must go right, then multiply.
