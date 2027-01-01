## The field's nitrogen ledger

### Advance Organizer

In 2021–22 natural gas prices jumped, and nitrogen fertilizer, which is made using that gas, became much more expensive. Many farmers had to decide whether to apply less.

Picture one of them. Rosa grows wheat, cuts her fertilizer by two thirds, and in the first season loses only a tenth of her harvest. She now gets far more grain from each kilogram of fertilizer she buys. Has her farm become better, or is something else paying for that harvest?

**Goal.** From what goes into a field and what leaves in the harvest, you will work out whether the soil is being drawn down, then track it over several seasons with a short script.

**What you need (quick refresher)**

- **Stepping a stock through time:** start with a value, loop over seasons, and apply an update rule (new = old + in − out) each time.
- **Where a crop's nitrogen comes from:** release from decaying organic matter (mineralisation), fixation by bacteria on legume roots, and synthetic fertilizer made by the Haber-Bosch process.

**When this applies.** Use it whenever someone claims a farming practice, subsidy or response to a price spike is "efficient", "low-input" or "sustainable" and you can find inputs and harvests.

> [!question] Entry Prediction  
> Three wheat fields have one season of records. Each tonne of grain carries off 20 kg of nitrogen (N).
>
| Field | N added (kg per hectare) | Grain (tonnes per hectare) |
| --- | --- | --- |
| A | 40 | 4.5 |
| B | 120 | 5.0 |
| C | 220 | 5.2 |
>
> Field A gets the most grain per kilogram of N added. Is its soil therefore in the best long-run shape? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **No.** Field A's harvest carried off 4.5 × 20 = 90 kg N, but only 40 kg was added. At least 50 kg came out of the soil's own reserve.
>
> Field B added 20 kg more than the grain removed. Field C added 116 kg more than the grain removed, which is a large amount not turned into food.
>
> Field A looks best on "grain per kilogram added" precisely because the soil supplied part of the harvest without appearing in that figure.

### Conceptual Why: draw a box around the field

Start with the truck leaving at harvest. Wheat grain that is 12.5% protein holds 125 kg of protein per tonne. Protein is about 16% nitrogen, so each tonne carries away:

$$
125 \times 0.16 = 20 \text{ kg N}
$$

That nitrogen is gone from the field. Now draw a boundary around the crop and its soil, and count what crosses it.

```mermaid
flowchart LR
    F["Synthetic fertilizer"] -->|"input"| S
    M["Manure brought from elsewhere"] -->|"input"| S
    X["Fixation on legume roots"] -->|"input"| C
    subgraph FIELD["Inside the field boundary"]
        S[("Soil nitrogen store")]
        C["Growing crop"]
        S -->|"uptake, including mineralised N"| C
    end
    C -->|"H: harvest removal"| T["Grain carried away"]
    S -->|"L: other exits"| O["Leaves by other routes"]
```

Measured from one harvest to the next, this is an ordinary mass balance, the same bookkeeping as your daily water ledger:

$$
\text{change in soil N} = I - H - L
$$

- $I$ is the **inputs** that cross into the field.
- $H$ is the **harvest removal**: yield × N per tonne.
- $L$ is whatever leaves by **any other route**. The next unit covers those routes.

**Why mineralisation is not an input.** The crop does use that nitrogen, but it was already inside the box. Think of the field as a bank account: moving money from locked savings into your wallet lets you spend it, but makes you no richer.

### Three tools

| New term | Calculation | Plain meaning |
| --- | --- | --- |
| **Nitrogen budget** | list $I$ and $H$ for one area and period | The field's deposits and harvest withdrawals |
| **Surplus** | $I - H$ | N added that the harvest did not carry off |
| **Nitrogen use efficiency (NUE)** | $H \div I$ (out ÷ in) | Share of the added amount that matches what was harvested |

A negative surplus is called **soil mining**: the harvest takes more than is put back, so NUE is above 100%.

Because $L$ can be zero or more but never negative, the soil can at best change by the surplus. That gives an asymmetric rule:

| What you find | What you can conclude |
| --- | --- |
| Surplus below 0 | The soil store **fell**, by at least the size of the shortfall |
| Surplus equal to 0 | The store did not rise, and fell if anything left by another route |
| Surplus above 0 | The store may have risen, held or fallen. You need $L$ to know |

So **unused nitrogen does not simply wait for next season**. The surplus is divided between the soil and other exits. Experiments that tag fertilizer nitrogen so it can be followed find that later crops recover only a small part of what the first crop did not take up.

### Worked Example: Rosa's five seasons

Fertilizer prices spike before season 3. The numbers are illustrative, with no manure or legumes.

| Season | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Fertilizer (kg N/ha) | 120 | 120 | 40 | 40 | 40 |
| Grain (t/ha) | 5.0 | 5.1 | 4.5 | 3.9 | 3.4 |

**Step 1: do season 3 by hand**, so you can check the script against it.

- Removal: 4.5 t/ha × 20 kg N/t = 90 kg N/ha. Tonnes cancel, which confirms the units.
- Surplus: 40 − 90 = **−50 kg N/ha**.
- NUE: 90 ÷ 40 = 2.25, or **225%**.

**Step 2: repeat it for every season.**

```python
fertilizer = [120, 120, 40, 40, 40]   # kg N per hectare
grain = [5.0, 5.1, 4.5, 3.9, 3.4]     # tonnes per hectare
n_per_tonne = 20                      # kg N in each tonne of grain

best_case_change = 0                  # ceiling on soil N change since the start

for season in range(len(fertilizer)):
    n_in = fertilizer[season]              # only what crosses into the field
    n_out = grain[season] * n_per_tonne    # what the harvest carries off
    surplus = n_in - n_out                 # negative means mining
    nue = n_out / n_in                     # out divided by in
    best_case_change = best_case_change + surplus   # a stock remembers earlier seasons
    print(season + 1, n_in, round(n_out), round(surplus),
          round(100 * nue), round(best_case_change))
```

Output columns are season, input, removal, surplus, NUE (%) and running total:

```text
1 120 100 20 83 20
2 120 102 18 85 38
3 40 90 -50 225 -12
4 40 78 -38 195 -50
5 40 68 -28 170 -78
```

**Step 3: read it, and say why.**

- NUE leaps in season 3, exactly when mining starts.
- The shortfall shrinks from 50 to 28. This is **not recovery**. The soil is still losing nitrogen, and the smaller harvest is removing less.
- Over seasons 3–5 the soil lost **at least** 50 + 38 + 28 = 116 kg N/ha.
- After season 2, Rosa does not have "38 kg in the bank". She has 38 minus whatever left by other routes.

### Worked Example, continued: money and land

**Why cutting back looked sensible.** Suppose wheat sells for $250 per tonne and fertilizer N rises from $1 to $3 per kg. The extra 80 kg N was buying about 0.5 t of grain, worth $125.

| Price of N | Cost of extra 80 kg | Worth it for one season? |
| --- | --- | --- |
| $1 per kg | $80 | Yes: $125 exceeds $80 |
| $3 per kg | $240 | No: $125 is less than $240 |

The one-season sum leaves out the drawdown. If the field could otherwise have held 5.0 t (an assumption), the season 5 gap is 1.6 t, worth $400.

**Why lower input can need more land.** To grow 1,000 t of wheat takes 1,000 ÷ 5.0 = 200 ha at the old yield, but 1,000 ÷ 3.4 ≈ 294 ha at the season 5 yield. Less fertilizer per hectare does not by itself mean a smaller total footprint.

### Faded Example: you complete it

A neighbour's wheat field gets fertilizer every season and bought-in manure for the first two. A report also says about 70 kg N/ha was mineralised each season.

> [!question] Fill the four blanks, then interpret
>
> 
>
```python
fertilizer = [60, 60, 60, 60]
manure = [80, 80, 0, 0]
grain = [4.8, 5.0, 4.7, 4.4]
n_per_tonne = 20
best_case_change = 0

for season in range(len(grain)):
    n_in = ________              # blank 1
    n_out = grain[season] * n_per_tonne
    surplus = ________           # blank 2
    nue = ________               # blank 3
    best_case_change = ________  # blank 4
    print(season + 1, round(surplus), round(100 * nue), round(best_case_change))
```
>
> Predict all four output rows. The final running total is positive. Does that show the field is safe?

> [!check]- Answer & Why
>
> 1. `fertilizer[season] + manure[season]`. Both cross into the field. The 70 kg mineralised stays out, because it was already inside.
> 2. `n_in - n_out`
> 3. `n_out / n_in`
> 4. `best_case_change + surplus`
>
| Season | Surplus | NUE | Running total |
| --- | --- | --- | --- |
| 1 | 44 | 69% | 44 |
| 2 | 40 | 71% | 84 |
| 3 | −34 | 157% | 50 |
| 4 | −28 | 147% | 22 |
>
> **Not safe.** The field has been mined since the manure stopped. The +22 is left over from earlier seasons, and it is only a ceiling: other exits may already have taken more than that. Read each season's surplus as well as the total.
>
> If you had added the 70 kg, season 3 would show a false surplus of +36 and hide the mining.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Straw is also carried away | $H$ is too small. Field B with 15 kg N in removed straw has a surplus of only 5, not 20 | Count everything removed. Straw left on the field does not cross the boundary |
| Legume crop | Leaving out fixation makes it look heavily mined | Include an estimate of fixation and say how uncertain it is |
| No inputs at all | `n_out / n_in` divides by zero and the script stops | Report the surplus, which is simply $-H$ |
| N per tonne changes | Grain short of N tends to have less protein, so a fixed 20 overstates $H$ | Use measured protein. In Rosa's season 5, at 17 kg/t the surplus is about −18, still negative |
| A dry season | Water becomes the limiting factor, harvest drops and surplus jumps with no change in fertilizer | Compare several seasons and check other things that changed |
| Very high surpluses in earlier years | A short, planned shortfall may be reasonable | Check soil tests. A shortfall that persists is the warning sign |

This budget also leaves out small inputs, such as nitrogen arriving in rain. When a surplus is close to zero, those can change its sign.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: judge a subsidy  
> A proposed subsidy rewards maize farms with NUE above 100%. Its showcase farm adds 30 kg N/ha each season and harvests 4.0, 3.5, then 3.0 t/ha. Maize here carries 15 kg N per tonne. A comparison farm adds 90 kg N/ha and holds 5.0 t/ha. There are no legumes or manure.
>
> 1. Write a loop that shows surplus, NUE and the running total for the showcase farm.
> 2. Do the same sums by hand for one season of the comparison farm.
> 3. The region needs 12,000 t of maize. Compare land needed using 3.0 and 5.0 t/ha.
> 4. Should the subsidy use this rule?

> [!check]- Answer & Why
>
> 
>
```python
grain = [4.0, 3.5, 3.0]
total = 0
for season in range(len(grain)):
    n_out = grain[season] * 15
    surplus = 30 - n_out
    total = total + surplus
    print(season + 1, surplus, round(100 * n_out / 30), total)
```
>
| Season | Removal | Surplus | NUE | Running total |
| --- | --- | --- | --- | --- |
| 1 | 60 | −30 | 200% | −30 |
| 2 | 52.5 | −22.5 | 175% | −52.5 |
| 3 | 45 | −15 | 150% | −67.5 |
>
> **Comparison farm:** removal 75, surplus +15, NUE 83%. The soil's change is unknown without $L$.
>
> **Land:** 12,000 ÷ 3.0 = 4,000 ha against 12,000 ÷ 5.0 = 2,400 ha. That is 1,600 ha more, which may mean giving up habitat and stored carbon, or pushing production elsewhere.
>
> **Verdict:** reject the rule. It pays for soil mining. A better rule would look at surplus over several seasons, penalise persistent shortfalls and large surpluses, and check yield and land needed. The comparison farm is not proven sustainable either.

> [!question] Transfer: a new setting  
> A hay meadow uses no synthetic fertilizer. Clover, a legume, fixes about 100 kg N/ha a year, and bought-in manure adds 30. The hay removed is 6 t/ha at 25 kg N per tonne.
>
> 1. The owner says, "No synthetic fertilizer, and legumes feed the soil, so nothing is being used up." Test this.
> 2. Another owner says, "Last year I added 80 kg more N than I harvested, so 80 is waiting for me." Test this.

> [!check]- Answer & Why
>
> 1. $I$ = 100 + 30 = 130. $H$ = 6 × 25 = 150. Surplus = −20 and NUE ≈ 115%. **The meadow is being mined**, by at least 20 kg N/ha a year if the estimates hold. The source of an input does not settle the question; the balance does. Because fixation is an estimate, measure it or track soil tests before being firm.
> 2. **Not supported.** 80 is the most that could have been added to the soil. The actual amount is 80 − $L$, which could be much smaller or even negative. Also, what stays may not be available to the next crop right away.

### Retention Anchors

**Decision triggers**

- "More efficient" → ask for inputs **and** harvest removal.
- "Low-input, so greener" → ask what happened to yield, soil store and land needed.
- A price spike cuts fertilizer use → run several seasons, not one.

**Invariants**

- Change in soil N = $I - H - L$.
- A negative surplus means the soil store fell. A positive surplus does not prove it rose.
- Only what crosses the field boundary counts.

**Error traps**

- Treating the highest NUE as the healthiest field.
- Counting surplus as savings for next season.
- Adding mineralisation as an input.
- Reading a shrinking shortfall as recovery.
- Judging hunger from a field budget alone. Whether food reaches people also depends on prices and distribution.
