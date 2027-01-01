## Reading Quantities: What '500 MW' and '900 kWh' Say

### Advance Organizer

**Where this sits:** This is Unit 1 of the course. Later you will judge power plant proposals, blackout post-mortems (reports on why the lights went out), storage claims and tariff (price list) cases. All of them begin with figures.

**What you need:** You need multiplication and division on a calculator, and the ability to read a simple table.

**Problem solved:** A figure can be wrong by a factor of a thousand and still look normal on the page. This unit teaches you to catch that.

All documents and prices here are invented for practice. Money is in Philippine pesos (PHP).

> [!question] Entry Prediction  
> Four documents describe a power plant:
>
> - A: **0.5 GW**
> - B: **500 MW**
> - C: **500,000 kW**
> - D: **500 kW**
>
> Which one does *not* match the others? Commit to an answer and a reason before opening.

> [!check]- Answer & Why  
> **D** is the odd one out. A, B and C show three different numbers but describe the same quantity. D shows the same number as B but is a thousand times smaller.
>
> If you compared only the numbers, you would group B with D, which is exactly backwards. The letters after the number change what the number means.

### Concrete-to-Abstract Model

#### Concrete: a folder of documents

Suppose you are handed these:

| Document | Line you read |
| --- | --- |
| Blackout post-mortem | "A **500 MW** generating unit tripped." (*Tripped* means it was automatically disconnected for protection.) |
| Household bill | "This month: **900 kWh**" |
| Solar curtailment report | "Curtailed: **150 GWh**" (*Curtailed* means solar output that was available but deliberately turned away.) |
| Rate-case filing (a utility's formal request to change prices) | "Yearly sales: **4.5 TWh**" |

Each figure has two parts you must keep together: a **number** and a **unit**. The unit says what is being counted and how big each count is. This is a **unit attached to a quantity**.

#### Representational: split the unit in two

| Written | Number | Prefix | Base unit |
| --- | --- | --- | --- |
| 500 MW | 500 | M (mega) | W (watt) |
| 900 kWh | 900 | k (kilo) | Wh (watt-hour) |
| 150 GWh | 150 | G (giga) | Wh |
| 4.5 TWh | 4.5 | T (tera) | Wh |

A **metric prefix** is a letter in front of a unit that means "multiply by this much".

| Prefix | Symbol | Means | In words |
| --- | --- | --- | --- |
| kilo | k | 1,000 | thousand |
| mega | M | 1,000,000 | million |
| giga | G | 1,000,000,000 | billion |
| tera | T | 1,000,000,000,000 | trillion |

**W and Wh are two different units.** For now, read each as a single name. The next unit explains what each one measures. Today's rule is that changing a prefix never turns one into the other.

Capital letters matter. A lowercase **m** means *milli* (one thousandth), while a capital **M** means *mega* (one million).

#### Structure: two separate ladders

```mermaid
flowchart TB
  subgraph L1["W ladder"]
    direction LR
    TW["TW"] -->|"number × 1000"| GW["GW"]
    GW -->|"number × 1000"| MW["MW"]
    MW -->|"number × 1000"| KW["kW"]
    KW -->|"number × 1000"| W["W"]
  end
  subgraph L2["Wh ladder"]
    direction LR
    TWh["TWh"] -->|"number × 1000"| GWh["GWh"]
    GWh -->|"number × 1000"| MWh["MWh"]
    MWh -->|"number × 1000"| KWh["kWh"]
    KWh -->|"number × 1000"| Wh["Wh"]
  end
```

Follow an arrow to a smaller prefix and you **multiply** the number by 1,000. Go against it, to a bigger prefix, and you **divide** by 1,000. No arrow connects the two ladders.

#### Abstract: conversion by canceling units

Because 1 MW and 1,000 kW are the same quantity, this fraction equals 1:

$$
\frac{1000\ \text{kW}}{1\ \text{MW}} = 1
$$

Multiplying by 1 cannot change a quantity, only the way it is written:

$$
500\ \text{MW} \times \frac{1000\ \text{kW}}{1\ \text{MW}} = 500{,}000\ \text{kW}
$$

MW appears on the top and on the bottom, so it **cancels**. The unit that survives is kW.

**The invariant (what always holds):** in a correct conversion, the number and the prefix move in opposite directions. A smaller prefix needs a bigger number.

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: the blackout figures

A post-mortem says the lost unit was **500 MW**. A restoration log says **500,000 kW**. A press summary says **500 GW**. Do they agree?

| Step | Action | Why |
| --- | --- | --- |
| 1 | Pick one target unit: MW | Numbers can be compared directly only in the same unit. |
| 2 | Log: $500{,}000\ \text{kW} \times \dfrac{1\ \text{MW}}{1000\ \text{kW}} = 500\ \text{MW}$ | kW goes on the bottom so that it cancels. |
| 3 | Press: $500\ \text{GW} \times \dfrac{1000\ \text{MW}}{1\ \text{GW}} = 500{,}000\ \text{MW}$ | GW goes on the bottom so that it cancels. |
| 4 | Compare: $500{,}000 \div 500 = 1000$ | A gap of exactly 1,000 strongly suggests a prefix slip. |

**Verdict:** the log agrees with the post-mortem. The press summary is a thousand times too large.

#### Worked example 2: the rate-case filing

A utility sells **4.5 TWh** a year and asks to add **PHP 0.50 per kWh**. How much extra money would that bill to customers in a year, if sales stay the same?

**Step 1. Match the units.** The price is stated per kWh, so the sales must be in kWh. One TWh is 1,000,000,000 kWh.

$$
4.5\ \text{TWh} \times \frac{1{,}000{,}000{,}000\ \text{kWh}}{1\ \text{TWh}} = 4{,}500{,}000{,}000\ \text{kWh}
$$

**Step 2. Apply the price.** Now kWh cancels and pesos survive.

$$
4{,}500{,}000{,}000\ \text{kWh} \times \frac{\text{PHP}\ 0.50}{1\ \text{kWh}} = \text{PHP}\ 2{,}250{,}000{,}000
$$

That is PHP 2.25 billion. A request that looks like half a peso is a very large sum across the whole utility.

#### Faded example 1: the curtailment report

A report says **0.15 TWh** of solar output was curtailed. A news item says **150 MWh**.

> [!question] Fill the blanks
>
> $$
> 0.15\ \text{TWh} \times \frac{\_\_\_\ \text{GWh}}{1\ \text{TWh}} = \_\_\_\ \text{GWh}
> $$
>
> Then decide whether the news item matches, and by what factor it differs if not.

> [!check]- Answer & Why
>
> $$
> 0.15\ \text{TWh} \times \frac{1000\ \text{GWh}}{1\ \text{TWh}} = 150\ \text{GWh}
> $$
>
> The news item does **not** match. 150 GWh is 150,000 MWh, so "150 MWh" is **1,000 times too small**. The writer kept the number 150 but attached the wrong prefix.

#### Faded example 2: the household bill

> [!question] Your turn  
> A bill shows **900 kWh** at an invented flat price of **PHP 12 per kWh**. An app shows **0.9 MWh** for the same month. Do the two readings agree, and what is the amount due?

> [!check]- Answer & Why  
> They agree: $0.9\ \text{MWh} \times \dfrac{1000\ \text{kWh}}{1\ \text{MWh}} = 900\ \text{kWh}$.
>
> The amount is $900 \times 12 = \text{PHP}\ 10{,}800$. Use the kWh figure because the price is per kWh. Using 0.9 would give PHP 10.80, a thousandfold slip.

#### Misconception repair: "The number is the point; the unit is decoration"

This is false in three different ways:

| Comparison | What it shows |
| --- | --- |
| 500 kW and 500 MW | Same number, quantities differ by 1,000 |
| 0.5 GW and 500 MW | Different numbers, same quantity |
| 500 MW and 500 MWh | Same number and prefix, but different base units, so not interchangeable |

So never copy a number without its whole unit. A spreadsheet column headed only "Capacity", holding 500, 0.5 and 500,000, cannot be safely compared or added.

#### The smell test for thousandfold slips

These are rough anchors for scale, not limits:

| Where you see it | Usual scale |
| --- | --- |
| Label on a household appliance | a few W to a few kW |
| Monthly household bill | hundreds of kWh, though homes vary widely |
| Large power station | hundreds of MW to a few GW |
| A whole country's yearly electricity total | often quoted in TWh |

If a home bill says 900 **MWh**, stop and check the source. An anchor tells you a figure is suspicious, while the original document tells you what it should be.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Converting 500 MW to kW turns 500 into 500,000. Why has the plant not become any bigger? And why can no prefix conversion turn 500 MW into a figure in MWh?

> [!check]- Answer & Why  
> Each kW is one thousandth of a MW, so you need 1,000 times as many of them to describe the same quantity. You multiplied by $\frac{1000\ \text{kW}}{1\ \text{MW}}$, which equals 1.
>
> A prefix only rescales its own base unit. MW is built on W and MWh is built on Wh. No "equals 1" fraction made from prefixes alone links them.

> [!question] 2. Audit a new filing  
> A filing states: "We serve 200,000 households, each billed 250 kWh a month. Total monthly sales are **50 TWh**. We request an extra PHP 0.40 per kWh."
>
> Find the error. Then give the correct extra amount per month, both for the whole utility and for one household.

> [!check]- Answer & Why  
> **Total sales:** $200{,}000 \times 250\ \text{kWh} = 50{,}000{,}000\ \text{kWh}$, which is **50 GWh**, not 50 TWh. The filing is 1,000 times too high.
>
> **Extra for the utility:** $50{,}000{,}000 \times 0.40 = \text{PHP}\ 20{,}000{,}000$ per month.
>
> **Extra per household:** $250 \times 0.40 = \text{PHP}\ 100$ per month.
>
> **Why the check works:** 50 TWh would mean PHP 20 billion extra, or PHP 100,000 per household each month. That clashes with the 250 kWh stated in the same filing.

> [!question] 3. Transfer to a storage claim  
> A brochure describes a battery as "**100 MW / 400 MWh**". A summary calls it "a **400 MW** battery". What went wrong, and is it a prefix slip?

> [!check]- Answer & Why  
> It is **not** a prefix slip, since both units use M. The summary took the number from the MWh figure and attached the unit MW. The brochure's MW figure is **100**.
>
> A storage claim can carry two figures with two base units, and each number must stay with its own. The next unit explains what each figure tells you about the battery.

### Retention Anchors

**Core primitives**

- A quantity is a number **and** a unit.
- k, M, G and T are steps of 1,000 upward from the base unit.
- A conversion factor is a fraction equal to 1.

**Causal edges**

- Smaller prefix → bigger number, same quantity.
- Unwanted unit placed opposite itself → it cancels.
- A gap of exactly 1,000 or 1,000,000 → suspect a prefix slip.

**Boundary conditions**

- Prefixes never convert W into Wh.
- Lowercase m (milli) is not capital M (mega).
- Scale anchors flag suspicious figures but do not prove them wrong.
- Converting units cannot repair a figure that was wrong at its source, or one that covers a different period (monthly versus yearly).

**Next:** *Power and Energy: The Rate and the Amount* explains what W and Wh each measure.
