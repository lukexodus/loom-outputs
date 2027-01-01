## Permanence: Carbon That Can Come Back

### Advance Organizer

**Where you are:** Chapter 4 of 9, Auditing Carbon-Offset Claims, unit 33 of 65.

**What you are building on:**

- **Counting Carbon in Trees:** sample plots give an estimate of the carbon a forest holds now, which is different from what it is promised to hold later.
- **How Long Does It Last?:** one CO₂ molecule leaves the air quickly, but the *extra* CO₂ added by fossil burning takes far longer to disappear.
- **Your First Simulation:** a `for` loop updates a stock one time step at a time.

**The problem this unit solves:** A buyer burns fossil fuel, pays for carbon stored in a forest, and says the two cancel. You will test how long that cancellation lasts.

**Words to know first:**

| Term | Plain meaning |
| --- | --- |
| **t CO₂** | Tonnes of carbon dioxide (1 tonne = 1,000 kg) |
| **Carbon credit** | A certificate that stands for 1 t CO₂ kept out of, or taken out of, the air |
| **Offset** | Using a credit to claim that your own emission is cancelled |
| **Disturbance** | An event, such as a fire, that knocks carbon out of a store |
| **Reversal** | Stored carbon returns to the air after a credit was counted for it |

> [!question] Entry Prediction  
> An airline burns fuel that releases 100,000 t of fossil CO₂. It buys credits for 100,000 t stored in a forest. Each year, disturbances release 1% of whatever the forest still holds, and nothing regrows.
>
> About how much is still stored after 100 years?
>
> - **A.** Nearly all of it, since 1% is tiny
> - **B.** About one third
> - **C.** None, since 1% × 100 years = 100%

> [!check]- Answer & Why  
> **B, about 37,000 t.** Each year removes 1% of *what is left*, not 1% of the original 100,000 t. The yearly loss therefore shrinks as the stock shrinks, so C is wrong. A is wrong because small losses repeated 100 times add up to most of the stock.

### Concrete-to-Abstract Model

#### Concrete case: a carbon balance sheet

The invented Ridge Forest project has already grown and measured 100,000 t CO₂ of extra storage. "Extra" means compared with the world without the project. An airline uses all of it to offset one year of fuel. Later, a fire releases 60,000 t.

| Carbon, compared with a world with neither flight nor project | At the deal | After the fire |
| --- | --- | --- |
| Taken out of fossil rock and burned | 100,000 t | 100,000 t |
| Locked in the project forest | 100,000 t | 40,000 t |
| **Extra in air, ocean, and other land** | **0 t** | **60,000 t** |

Each column closes by conservation of mass: carbon that left the rock and is not locked in the forest must be somewhere else.

The fire did not undo the flight. It removed part of the thing that was balancing the flight. For those 60,000 t, the offset only **postponed** the emission.

#### Reversal risk

**Reversal risk** is the chance that stored carbon comes back out.

| Cause | How the carbon leaves | Deliberate? |
| --- | --- | --- |
| Fire | Some burns to CO₂ at once; dead wood then decays over years | Sometimes |
| Pests and disease | Trees die, then decay over years | No |
| Logging | Some is released soon; some stays in wood products for years or decades | Yes |

#### Structural diagram

```mermaid
flowchart LR
    R["Fossil carbon in rock"] -->|"burning fuel"| F["Fast cycle: air, ocean, land"]
    F -->|"tree growth removes CO2"| P["Project forest stock"]
    P -->|"reversal: fire, pests, logging"| F
    F -.->|"return to rock: hundreds of thousands of years"| R
```

The forest sits *inside* the fast cycle; it is drawn separately so you can track it. Carbon can move from rock into the fast cycle quickly, but the trip back is extremely slow. Moving it into a tree does not put it back in the rock.

#### Simulate the store

```python
stored = 100000                     # t CO2 locked in the project forest
for year in range(1, 1001):         # years 1, 2, ..., 1000
    stored = stored * (1 - 0.01)    # keep 99% of what was there
    if year in (20, 100, 1000):     # report only these years
        print(year, round(stored))
```

The output is about 81,791 t, then 36,603 t, then 4 t. The 1% rate is invented for teaching; a real rate has to be estimated for the particular forest.

#### Compare the two clocks

Now look at the other side of the trade. In model experiments that add one large pulse of CO₂, roughly a quarter of the added concentration is still there a millennium later. The values below are rounded, and they vary with the model, the pulse size, and the starting climate. [proquest](https://www.proquest.com/docview/2414643349)

| Years later | Forest promise still holding (simulation) | Share of a CO₂ pulse still in air (approximate) |
| --- | --- | --- |
| 0 | 100% | 100% |
| 20 | 82% | 60% |
| 100 | 37% | 40% |
| 1,000 | about 0.004% | 25% |

Read the columns separately. The right column falls because the ocean and land absorb CO₂, but that carbon is still in the fast cycle. The similar numbers at 100 years do **not** mean the two balance. To cancel the flight, the left column would need to stay at 100%.

This is also why turnover is not the same as loss. A healthy forest can swap individual carbon atoms in and out while its total stock holds steady. Permanence asks about the **total**: does the extra stock stay there?

#### The invariant

$$
\text{extra carbon outside rock} = \text{fossil carbon released} - \text{extra carbon still locked by the project}
$$

**Durability mismatch** is the gap between how long the storage can be relied on (often promised in decades, sometimes a century) and how long the fossil addition persists (thousands of years and more). Even a kept 100-year promise leaves this mismatch.

### Worked → Faded Practice + Misconception Repair

#### The tool: a buffer reserve

A **buffer reserve** is a set of credits that are held back and never sold. When a reversal happens, the program cancels buffer credits equal to the loss. It works like shared insurance.

Cancelling a credit puts **no carbon back** into any tree. It works only because the buffer credit stands for stored carbon that no buyer is using. Once the buffer is used up, further losses are not covered.

#### Worked example

Ridge Forest starts again with 100,000 t measured and holds back 20% as its buffer. To keep the arithmetic visible, this example uses one project and no regrowth.

**Step 1: Split the credits before selling.**  
Buffer = 20% × 100,000 = 20,000. Sold = 80,000.  
*Why:* protection has to be set aside before anyone claims those tonnes.

**Step 2: Step through each disturbance.**  
*Why:* subtract each loss from the physical stock, because that carbon really left. Subtract it from the buffer too, because the buffer must cover it.

| Year | Event | Stored | Buffer left | Uncovered |
| --- | --- | --- | --- | --- |
| 0 | Start | 100,000 | 20,000 | 0 |
| 12 | Fire releases 15,000 | 85,000 | 5,000 | 0 |
| 27 | Beetles release 10,000 | 75,000 | 0 | 5,000 |
| 45 | Logging releases 30,000 | 45,000 | 0 | 35,000 |

**Step 3: Check closure.**  
Sold − stored = 80,000 − 45,000 = 35,000 uncovered. This matches the table.  
*Why:* a second route to the same number catches bookkeeping errors.

The same ledger as a loop, where a negative buffer means a shortfall:

```python
stored = 100000
buffer = 20000
for year in range(1, 101):
    loss = 0
    if year == 12: loss = 15000     # fire
    if year == 27: loss = 10000     # beetles
    if year == 45: loss = 30000     # logging
    stored = stored - loss
    buffer = buffer - loss
print(stored, buffer)               # 45000 -35000
```

Under the earlier steady 1% loss, this 20% buffer would run out in year 23, when storage first drops below the 80,000 t sold.

#### Faded practice

> [!question] Finish the ledger  
> A project measures 60,000 t and holds back 15%. In year 8, pests release 4,000 t. In year 19, a fire releases **half of what is still standing**.
>
> 1. Buffer = ____ and sold = ____
> 2. After year 8: stored = ____ and buffer left = ____
> 3. After year 19: stored = ____ and uncovered = ____
> 4. Check closure with a second calculation.

> [!check]- Answer & Why
>
> 1. Buffer = 0.15 × 60,000 = **9,000**; sold = **51,000**.
> 2. Stored = 60,000 − 4,000 = **56,000**; buffer left = 9,000 − 4,000 = **5,000**.
> 3. The fire releases half of 56,000, which is 28,000. Stored = **28,000**. The loss exceeds the remaining buffer, so uncovered = 28,000 − 5,000 = **23,000**.
> 4. Sold − stored = 51,000 − 28,000 = **23,000**.
>
> The common slip is taking half of the original 60,000. A fire can only burn what is there when it arrives.

#### Misconception repair: "Carbon stored in a tree is stored for good"

**Why it sounds right:** trees can live for centuries, and wood looks solid.

**Why it is wrong:** a forest is a stock. Growth is its inflow. Respiration, decay, fire, and harvest are outflows. It keeps its carbon only while inflows keep pace with outflows, and nothing guarantees that.

**Real case:** California's forest offset program aims to back its credits for a century using a buffer pool. A 2022 analysis found that, in under ten years, fires had used up close to a fifth of the whole pool. That was nearly all of the share meant to handle a century of fire. Program figures may have changed since that study. [frontiersin](https://www.frontiersin.org/articles/10.3389/ffgc.2022.930426/bibTex)[doaj](https://doaj.org/article/f775383a2e7943fdb7c0a84140ebf844)

#### Three related traps

| Claim | Repair |
| --- | --- |
| "An offset guarantees net removal." | Some credits are for *avoided* emissions, which remove nothing from the air. Removals can also be reversed. |
| "Ten quiet years show the forest is safe." | A short quiet spell is weather and chance. Risk comes from long-run fire statistics, and those can shift as climate changes. |
| "After a fire, it simply grows back." | Regrowth may refill the store over decades, or repeat fire or drier conditions may leave shrubs or grass holding less carbon. Count regrowth when it is measured. |

### Exit Check (Production & Transfer)

> [!question] Audit a mangrove impact assessment  
> An invented resort's assessment says:
>
> *"Construction will release 6,000 t of fossil CO₂. Our new mangroves will hold 6,000 t when mature, permanently neutralising it. No storm has damaged this coast in five years, so a 10% buffer is ample."*
>
> 1. **Explain:** Why is storing carbon in trees not an equal trade for releasing fossil carbon?
> 2. **Simulate by hand:** Be generous and assume the 6,000 t is already stored. The buffer is 10%. A severe storm every 25 years releases 30% of what is standing, with no regrowth. Find the stored and uncovered tonnes at years 25 and 100.
> 3. **Critique:** Name two faults in the assessment's wording or reasoning.

> [!check]- Answer & Why  
> **1. Explanation.** Burning fossil fuel moves carbon from a very slow store (rock) into the fast cycle, where the addition persists for thousands of years and more. Planting moves carbon between parts of the fast cycle, and a storm can move it back. The trade holds only while the trees' extra carbon stays locked.
>
> **2. Ledger.** The buffer is 600 t, so 5,400 t are sold.
>
> - Year 25: stored = 6,000 × 0.7 = **4,200 t**. Uncovered = 5,400 − 4,200 = **1,200 t**.
> - Year 100 (four storms): stored = 6,000 × 0.7 × 0.7 × 0.7 × 0.7 ≈ **1,441 t**. Uncovered ≈ 5,400 − 1,441 = **3,959 t**.
>
> The first storm releases 1,800 t, three times the buffer. Regrowth between storms would reduce the shortfall, so its rate is something the assessment should measure and report.
>
> **3. Faults (any two).**
>
> - **Promised, not measured:** "will hold when mature" describes carbon that does not exist yet.
> - **Five years is too short:** suppose each year has an independent 1-in-25 chance of such a storm. Five storm-free years still happen about 82% of the time (0.96 multiplied by itself five times).
> - **"Permanently" is unsupported:** the trees face storms, and the fossil addition can outlast any management promise. Using 25% as a rough guide, about 1,500 t of the 6,000 t pulse would still be in the air after 1,000 years.
> - **Past rates may not hold:** storm damage risk can change as climate and sea level change.

### Retention Anchors

**Core primitives**

- **Reversal risk:** stored carbon can return through fire, pests, logging, or storms.
- **Durability mismatch:** storage is reliable for far less time than a fossil addition persists.
- **Buffer reserve:** unsold credits cancelled to cover reversals.

**Causal edges**

- Fossil burning → more carbon in the fast cycle for a very long time.
- Tree growth → temporary or lasting storage, depending on whether the stock is kept.
- Disturbance → lower stored stock → carbon returns to the fast cycle.
- Reversals greater than the buffer → credits with no stored carbon behind them.

**Boundary conditions**

- A constant yearly loss is a simplification; real losses come in uneven bursts.
- "No regrowth" overstates the loss where forests recover, and counting on recovery understates risk where they do not.
- Fire and logging do not release all the carbon at once.
- A buffer covers bookkeeping up to its size. It neither removes the risk nor restores burned carbon.
- A measured stock today says what is there today, not what will remain.

**One-line test:** *How much extra carbon is still stored, for how long, and who covers it if it comes back?*
