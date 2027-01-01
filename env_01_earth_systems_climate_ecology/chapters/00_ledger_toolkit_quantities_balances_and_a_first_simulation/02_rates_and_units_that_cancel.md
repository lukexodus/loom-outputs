## Rates and Units That Cancel

### Advance Organizer

**Goal.** By the end, you can turn a per-day flow into a per-year flow, work out how much builds up over time, and reject a calculation whose units do not work out.

**What you already have**

- **The ledger rule:** change in stock = inflows − outflows.
- **Rearranging an equation:** if you know two of its three quantities, you can solve for the third.

**Words used here**

- **Unit:** the word that says what a number counts, such as litres, days or tonnes.
- **Tonne:** a unit of weight, roughly the weight of a small car.
- **Carbon:** here, the material that living things take from the air as they grow and give back when they rot or burn.

**When to use this procedure.** Use it whenever a claim contains "per day", "per year", "each month" or "annually" (which means "per year").

All numbers in this unit are invented for practice. One year is taken as 365 days, ignoring leap years.

> [!question] Entry Prediction  
> A tree project takes in 3 tonnes of carbon per day. A factory releases 900 tonnes of carbon per year. Someone says, "3 is tiny next to 900, so the project barely matters."
>
> Before reading on, decide whether you agree, and write down why.

> [!check]- Answer & Why  
> The conclusion does not follow. The 3 covers **one day**, while the 900 covers **a whole year**. Put both on a yearly footing: 3 tonnes on each of 365 days is 1,095 tonnes per year, which is more than 900.
>
> Comparing the bare numbers fails because their units differ. This answer also assumes the project really takes in 3 tonnes every day, which would need checking.

---

### Conceptual Why + Worked Example

#### Start concrete: a filling barrel

Rainwater drips into an empty barrel. Every day, 4 litres arrive, and none leaves.

| Days passed | Repeated addition | Water in barrel |
| --- | --- | --- |
| 1 | 4 | 4 litres |
| 2 | 4 + 4 | 8 litres |
| 3 | 4 + 4 + 4 | 12 litres |
| 5 | 4 + 4 + 4 + 4 + 4 | 20 litres |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 130" role="img" aria-label="(svg_diagram) Five equal blocks of 4 litres, one per day, joined into 20 litres" width="100%">  
<title>(svg_diagram) Five days of 4 litres each make 20 litres</title>  
<g fill="none" stroke="currentColor" stroke-width="1.5">  
<rect x="10" y="20" width="100" height="40" /><rect x="110" y="20" width="100" height="40" /><rect x="210" y="20" width="100" height="40" /><rect x="310" y="20" width="100" height="40" /><rect x="410" y="20" width="100" height="40" />  
<path d="M10 90 L10 100 L510 100 L510 90" />  
</g>  
<g fill="currentColor" font-size="14" text-anchor="middle" font-family="sans-serif">  
<text x="60" y="45">4 litres</text><text x="160" y="45">4 litres</text><text x="260" y="45">4 litres</text><text x="360" y="45">4 litres</text><text x="460" y="45">4 litres</text>  
<text x="60" y="78">Day 1</text><text x="160" y="78">Day 2</text><text x="260" y="78">Day 3</text><text x="360" y="78">Day 4</text><text x="460" y="78">Day 5</text>  
<text x="260" y="120">Total after 5 days: 20 litres</text>  
</g>  
</svg>

Adding the same number again and again is multiplication. That gives the rule:

$$
\text{amount} = \text{rate} \times \text{time}
$$

A **rate** is an amount *per* unit of time, and "per" means "for each". The rule works when the rate stays **steady**, because only then is every block the same size.

#### A rate is not an amount

|  | Amount | Rate |
| --- | --- | --- |
| Question it answers | How much? | How fast? |
| Example | 20 litres | 4 litres per day |
| Does it say how long it took? | No | It says how much arrives in each day, not how many days passed |

"4 litres per day" does not tell you what is in the barrel. After one day it holds 4 litres, and after 100 days it could hold 400, if the barrel is big enough and nothing leaks.

#### Why units cancel

Write the units along with the numbers. "Per day" goes on the bottom of a fraction:

$$
\frac{4\ \text{litres}}{1\ \text{day}} \times 5\ \text{days} = (4 \times 5)\ \text{litres} \times \frac{\text{days}}{\text{day}} = 20\ \text{litres}
$$

Days divided by days is 1, just as 5 divided by 5 is 1. So the day units **cancel**, leaving litres. "Day" and "days" are the same unit.

To change a per-day rate into a per-year rate, multiply by $\frac{365\ \text{days}}{1\ \text{year}}$. The top and bottom describe the same stretch of time, so this changes how the rate is written without changing how fast anything happens.

#### Worked example: a forest's carbon balance sheet

A forest takes in **3 tonnes of carbon per day**. Rotting wood releases **400 tonnes of carbon per year**. These are the only flows, and both are steady. How much does the carbon stored in the forest change in **2 years**?

**Step 1. Name the stock and the unit you want.**  
The stock is carbon stored in the forest, and the answer must be in tonnes.  
*Why:* a target unit lets you tell whether you have finished.

**Step 2. Label each number.**  
3 tonnes per day is an inflow rate. 400 tonnes per year is an outflow rate. 2 years is a time.  
*Why:* rates must be multiplied by a time before they become amounts.

**Step 3. Match the time units.**

$$
\frac{3\ \text{tonnes}}{\text{day}} \times \frac{365\ \text{days}}{\text{year}} = 1095\ \frac{\text{tonnes}}{\text{year}}
$$

*Why:* you cannot subtract a per-year number from a per-day number.

**Step 4. Apply the ledger rule.**

$$
1095 - 400 = 695\ \text{tonnes per year}
$$

*Why:* the stock grows only by what comes in beyond what goes out.

**Step 5. Multiply by the time.**

$$
\frac{695\ \text{tonnes}}{\text{year}} \times 2\ \text{years} = 1390\ \text{tonnes}
$$

*Why:* years cancel, leaving tonnes, the unit named in Step 1. The stored carbon **rises by 1,390 tonnes**.

#### The procedure at a glance

```mermaid
flowchart TD
    A["Read each number with its unit"] --> B{"Is it per unit of time?"}
    B -->|"Yes: a rate"| C["Match its time unit to the others"]
    B -->|"No: e.g. a one-time amount"| D["Do not multiply by time"]
    C --> E["Multiply rate by time"]
    E --> F{"Is the leftover unit the one you want?"}
    F -->|"No"| G["Reject the calculation as written"]
    F -->|"Yes"| H["Ledger: amounts in minus amounts out"]
    D --> H
    H --> I["Check: steady rates? any flows missing?"]
```

---

### Faded Example

> [!question] Your turn: fill the blanks  
> A **peat bog** is a soggy wetland where dead plants pile up without fully rotting. One bog takes in **2 tonnes of carbon per day** and releases **500 tonnes per year**. During this period, a single fire also releases **300 tonnes**. What is the change in stored carbon over **4 years**?
>
> 1. Inflow per year: 2 tonnes per day × ______ = ______ tonnes per year
> 2. Steady change per year: ______ − ______ = ______ tonnes per year
> 3. Steady change over 4 years: ______ × ______ = ______ tonnes
> 4. Include the fire: ______ − ______ = ______ tonnes
>
> Then explain why the 300 is handled differently from the 500.

> [!check]- Answer & Why
>
> 1. 2 × **365 days per year** = **730** tonnes per year
> 2. **730 − 500** = **230** tonnes per year
> 3. **230 × 4 years** = **920** tonnes
> 4. **920 − 300** = **620** tonnes, so the stored carbon rises by 620 tonnes.
>
> **Why:** 500 tonnes *per year* is a rate, so it happens again in each of the 4 years. The fire's 300 tonnes is already an amount and happens once. Multiplying it by 4 would invent three fires that never happened.

---

### Boundary Conditions & Failure Modes

Units that work out are **necessary but not enough**. A calculation can have perfect units and still be wrong.

**1. The rate is not steady.** Suppose 50 litres of rain land in your barrel today. Multiplying by 365 gives 18,250 litres, with tidy units. It is still a poor claim about the year, because tomorrow may be dry. **Weather** is what happens on particular days. **Climate** is the long-run pattern of weather over many years, often 30. One day's weather does not give you the climate.

**2. The system changes the rate.** Suppose hunters stop killing wolves, wolves return, deer numbers fall, and young trees survive better. This chain reaction down a food chain is called a **trophic cascade**. The first year's regrowth rate may not hold for 50 years. Recovery can stall, speed up or settle into a state unlike the old one. Removing the cause of damage does not guarantee a steady march back.

**3. A flow is missing.** "The trees take in 100 tonnes per year" describes an inflow only. It does not show that the stock is growing until you know the outflows.

**4. A rate has two "per"s.** For "0.01 tonnes per tree per year", you need both a number of trees and a number of years:

$$
\frac{0.01\ \text{tonnes}}{\text{tree} \times \text{year}} \times 5000\ \text{trees} \times 10\ \text{years} = 500\ \text{tonnes}
$$

This also assumes all 5,000 trees stay alive and each keeps the same rate.

---

### Exit Check (Unassisted Problem & Transfer)

Work both without looking back.

> [!question] 1. An offset advertisement  
> A **carbon offset** is a payment to a project that claims to remove carbon or prevent its release, to balance the buyer's own release.
>
> An advertisement says: "Our trees take in 500 tonnes of carbon per year. Over 10 years, 500 × 10 = 5,000 tonnes per year. That balances your 500 tonnes per year ten times over."
>
> The small print says that dying and cut trees release 450 tonnes per year. Assume all rates are steady and these are the project's only flows.
>
> Find the unit error, calculate the project's change in stored carbon over 10 years, and compare it with what the buyer releases in that time.

> [!check]- Answer & Why  
> **Unit error:** (tonnes per year) × years = **tonnes**, not tonnes per year. The years cancel.
>
> **Project:** 500 − 450 = 50 tonnes per year, and 50 × 10 = **500 tonnes** stored.
>
> **Buyer:** 500 tonnes per year × 10 years = **5,000 tonnes** released.
>
> The project stores 4,500 tonnes less than the buyer releases. **Why:** the advertisement counted the inflow and ignored the outflow. Buying an offset does not by itself guarantee that carbon was removed, or that it will stay stored.

> [!question] 2. Transfer: an impact assessment  
> A report assesses a plan to drain a bog that holds **9,000 tonnes** of carbon. It predicts a release of **2 tonnes per day** and concludes: "2 is tiny compared with 9,000, so the impact is small. This rate will continue for 20 years."
>
> Judge both sentences. If the rate did stay steady, how long would the stored carbon last? Assume nothing is added to the bog.

> [!check]- Answer & Why  
> **First sentence:** it compares a rate (tonnes per day) with an amount (tonnes), so "tiny" has not been shown. The yearly release is 2 × 365 = 730 tonnes.
>
> **Second sentence:** 730 tonnes per year × 20 years = 14,600 tonnes, which is more than the bog holds. That is impossible with nothing being added.
>
> **How long:** rearrange amount = rate × time into time = amount ÷ rate:
>
> $$
> \frac{9000\ \text{tonnes}}{730\ \text{tonnes per year}} \approx 12.3\ \text{years}
> $$
>
> Tonnes cancel, leaving years. **Why it matters:** the report's claim of a steady rate for 20 years cannot be right. In a real bog the release rate might slow as carbon runs low, so 12.3 years is what the steady-rate assumption implies, not a forecast.

---

### Retention Anchors

**Decision triggers**

- You see "per": you have a rate, so ask "over how long?"
- You see two time units: match them before adding, subtracting or comparing.
- You see "removes" or "takes in": ask what flows out.

**Invariants**

- amount = steady rate × time
- change in stock = amounts in − amounts out, over the **same period**
- Matching units on the top and bottom cancel.

**Error traps**

| Trap | Repair |
| --- | --- |
| Comparing a per-day number with a per-year number | Convert to the same time unit |
| Treating a rate as an amount | Multiply by the time it lasts |
| Multiplying a one-time amount by years | Count it once |
| Trusting a result because its units work | Check steadiness and missing flows |
