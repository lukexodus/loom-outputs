## Cohorts: The Growth Mirage

### Advance Organizer

**Where you are:** Chapter 6 of 9, unit 41 of 53. You can already analyze one order, one store and one subscriber. Now you follow *groups* of customers through time.

**What you bring:**

- **Lifetime value:** the total contribution (revenue minus variable costs) expected from a customer rests on fragile assumptions, especially how long they stay.
- **Same-store sales:** comparing only stores open in both periods stops new openings from hiding weakness in old ones.
- **The growth trap:** growth can consume cash because spending comes before the money it brings back.
- **The leaky bucket:** subscribers pour in at the top while cancellations (churn) drain out the bottom.

**The problem this unit solves:** A company's revenue more than doubled. Is the business healthy, or is it pouring water faster into a leaking bucket?

> [!question] Entry Prediction  
> Kettle Box sells meal kits by subscription. All figures are in thousands of dollars.
>
|  | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- |
| Revenue | 200 | 500 | 1,050 | 2,125 |
| Customer acquisition spending | 200 | 400 | 800 | 1,600 |
>
> Variable costs are 60% of revenue, and fixed overhead is 300 a year. In 2027, management **stops all acquisition spending**. Which happens?
>
> - **A.** Revenue keeps rising, and losses continue.
> - **B.** Revenue stays about flat, and losses disappear.
> - **C.** Revenue falls sharply, and the loss turns into a profit.
> - **D.** Revenue falls sharply, and the loss gets bigger.
>
> Write down your choice and one sentence of reasoning.

> [!check]- Answer & Why  
> **C**, given the customer behavior revealed below. Revenue halves to 1,062.5, and a loss of 1,050 becomes a profit of 125.
>
> **Why:** The big acquisition cost vanishes at once, while existing customers leave gradually enough to still provide revenue in 2027. The profit does not show that the business became healthy. The total revenue line cannot tell you any of this, so you need to split it apart.

---

### Concrete-to-Abstract Model

#### Step 1: What the income statement shows

| Kettle Box ($ thousands) | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- |
| Revenue | 200 | 500 | 1,050 | 2,125 |
| Variable costs (60%) | (120) | (300) | (630) | (1,275) |
| **Contribution margin** | **80** | **200** | **420** | **850** |
| Acquisition spending | (200) | (400) | (800) | (1,600) |
| Fixed overhead | (300) | (300) | (300) | (300) |
| **Operating profit (loss)** | **(420)** | **(500)** | **(680)** | **(1,050)** |

A hopeful reader says: "Revenue is up more than tenfold. The loss was 210% of revenue in 2023 and only about 49% in 2026. Keep growing and profit will come."

Both facts are correct. The conclusion does not follow from them.

#### Step 2: Split revenue by when customers arrived

A **customer cohort** is a group of customers who first bought in the same period. You follow that group over time and **never add newcomers to it**.

To keep the arithmetic clean, assume each cohort joins at the start of its year.

| Cohort (year joined) | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- |
| 2023 | 200 | 100 | 50 | 25 |
| 2024 |  | 400 | 200 | 100 |
| 2025 |  |  | 800 | 400 |
| 2026 |  |  |  | 1,600 |
| **Total revenue** | **200** | **500** | **1,050** | **2,125** |

Read the table in two directions:

- **Down a column:** all cohorts add up to that year's revenue.
- **Across a row:** you see the life of one group. Every group here loses half its revenue each year.

To compare cohorts fairly, compare them **at the same age**: first year with first year, second year with second year.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Stacked bars of revenue by cohort (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Revenue by cohort (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="330" fill="`#ffffff`" />  
<text x="20" y="22" fill="`#111111`" font-weight="bold">Revenue by cohort, thousands (svg_diagram)</text>  
<rect x="24" y="44" width="14" height="14" fill="`#1b4965`" /><text x="45" y="56" fill="`#111111`">2023 cohort</text>  
<rect x="24" y="66" width="14" height="14" fill="`#2a9d8f`" /><text x="45" y="78" fill="`#111111`">2024 cohort</text>  
<rect x="24" y="88" width="14" height="14" fill="`#e9c46a`" /><text x="45" y="100" fill="`#111111`">2025 cohort</text>  
<rect x="24" y="110" width="14" height="14" fill="`#e76f51`" /><text x="45" y="122" fill="`#111111`">2026 cohort</text>  
<line x1="60" y1="290" x2="600" y2="290" stroke="`#333333`" />  
<rect x="90" y="266" width="80" height="24" fill="`#1b4965`" />  
<rect x="220" y="278" width="80" height="12" fill="`#1b4965`" /><rect x="220" y="230" width="80" height="48" fill="`#2a9d8f`" />  
<rect x="350" y="284" width="80" height="6" fill="`#1b4965`" /><rect x="350" y="260" width="80" height="24" fill="`#2a9d8f`" /><rect x="350" y="164" width="80" height="96" fill="`#e9c46a`" />  
<rect x="480" y="287" width="80" height="3" fill="`#1b4965`" /><rect x="480" y="275" width="80" height="12" fill="`#2a9d8f`" /><rect x="480" y="227" width="80" height="48" fill="`#e9c46a`" /><rect x="480" y="35" width="80" height="192" fill="`#e76f51`" />  
<g fill="`#111111`" text-anchor="middle">  
<text x="130" y="259">200</text><text x="260" y="223">500</text><text x="390" y="157">1,050</text><text x="520" y="29">2,125</text>  
<text x="130" y="310">2023</text><text x="260" y="310">2024</text><text x="390" y="310">2025</text><text x="520" y="310">2026</text>  
</g>  
</svg>

Each color **shrinks** from left to right. The bar grows only because each new color on top is twice the size of the last.

#### Step 3: Measure what existing customers do

**Net revenue retention (NRR)** asks: of the revenue that last year's customers produced, how much do *those same customers* produce this year?

$$
\text{NRR} = \frac{\text{this year's revenue from customers you had last year}}{\text{last year's revenue from those customers}}
$$

It includes cancellations, smaller orders, and expansion (existing customers buying more). It **excludes new customers**.

For Kettle Box in 2026:

$$
\text{NRR} = \frac{25 + 100 + 400}{50 + 200 + 800} = \frac{525}{1{,}050} = 50\%
$$

Revenue grew about 102% while existing-customer revenue fell by 50%. NRR can exceed 100%, which means expansion more than replaces what was lost.

#### Step 4: See the mask

**New sales masking decay** means that revenue from newcomers is large enough to hide the shrinking revenue of existing customers.

```mermaid
flowchart LR
    A["2025 revenue: 1,050"] -->|"NRR 50%"| B["Kept in 2026: 525"]
    A -->|"decay"| L["Lost: 525"]
    S["Acquisition spending: 1,600"] -->|"buys"| N["2026 cohort: 1,600"]
    B --> C["2026 revenue: 2,125"]
    N --> C
    C -->|"NRR 50% again"| H["2027 loses 1,062.5 before any new sales"]
```

This is a roll-forward, like the ones you built for retained earnings and cash:

$$
\text{Revenue this year} = (\text{Revenue last year} \times \text{NRR}) + \text{New-cohort revenue}
$$

**What always holds under these definitions:** revenue grows only if new-cohort revenue exceeds the revenue lost from existing customers. A bigger company with the same NRR has a **bigger hole to refill** every year.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked Example: Does a cohort ever pay back?

**Step 1: Turn the cohort's revenue into contribution.**  
The 2023 cohort cost 200 to acquire. Contribution is 40% of its revenue.

| 2023 cohort | 2023 | 2024 | 2025 | 2026 |
| --- | --- | --- | --- | --- |
| Revenue | 200 | 100 | 50 | 25 |
| Contribution (40%) | 80 | 40 | 20 | 10 |
| Running total | 80 | 120 | 140 | **150** |

*Why contribution?* Revenue spent on food and delivery is not available to repay acquisition spending.

**Step 2: Look past the table.**  
Assume revenue keeps halving. The sum 1 + 0.5 + 0.25 + 0.125 + … gets ever closer to 2 but never passes it. Lifetime revenue therefore approaches 400, and lifetime contribution approaches 160.

*Why this matters:* 160 is less than the 200 spent. This cohort **never pays back**, even before any fixed overhead. Its lifetime value to acquisition cost ratio is $160 / 200 = 0.8$.

**Step 3: Scale it up.**  
The 2026 cohort cost 1,600 and on the same pattern returns at most 1,280.

*Why this matters:* Each acquisition dollar returns 80 cents. Faster growth destroys more money.

**Step 4: Test the fragile assumption.**  
Let $r$ be the share of revenue kept each year. Lifetime revenue is the first-year amount divided by $(1-r)$. Contribution just equals spending when:

$$
\frac{0.40}{1-r} = 1 \quad\Rightarrow\quad r = 60\%
$$

*Why this matters:* The verdict depends on retention. Above 60% the cohort eventually pays back, and below 60% it does not.

**Step 5: Stop acquisition in 2027.**

| ($ thousands) | 2026 | 2027 | 2028 |
| --- | --- | --- | --- |
| Revenue | 2,125 | 1,062.5 | 531.25 |
| Contribution (40%) | 850 | 425 | 212.5 |
| Acquisition spending | (1,600) | 0 | 0 |
| Fixed overhead | (300) | (300) | (300) |
| **Operating profit (loss)** | **(1,050)** | **125** | **(87.5)** |

*Why profit appears, then vanishes:* Stopping acquisition removes a cost immediately. The cohorts then keep decaying, and soon their contribution cannot cover fixed overhead.

#### Profit is still not cash

The case above assumes customers pay on delivery. Now suppose some pay in advance, creating **deferred revenue** (a liability for kits still owed). Say that balance falls from 200 to 100 during 2027.

Ignoring other balance changes, interest and taxes:

$$
\text{Operating cash flow} = 125 + (100 - 200) = 25
$$

The income statement shows a profit of 125, but operations bring in only 25 of cash. Customers had paid earlier for some of 2027's revenue.

#### Faded Practice

> [!question] Hold spending flat instead  
> Kettle Box spends 1,600 on acquisition in both 2027 and 2028. Each new cohort brings 1,600 in its first year, and every cohort keeps 50% thereafter.
>
> 1. *(Done for you)* Revenue kept in 2027 = 2,125 × 50% = 1,062.5.
> 2. Find 2027 total revenue and its percentage growth.
> 3. Find 2027 operating profit or loss.
> 4. Repeat steps 1 to 3 for 2028.
> 5. At what revenue level would growth stop?

> [!check]- Answer & Why
>
|  | 2027 | 2028 |
| --- | --- | --- |
| Kept revenue | 1,062.5 | 1,331.25 |
| New cohort | 1,600 | 1,600 |
| Total revenue | 2,662.5 | 2,931.25 |
| Growth | 25.3% | 10.1% |
| Contribution (40%) | 1,065 | 1,172.5 |
| Operating loss (after 1,600 and 300) | (835) | (727.5) |
>
> Growth stops when the revenue lost equals the new revenue: $50\% \times R = 1{,}600$, so $R = 3{,}200$.
>
> **Why:** Spending held flat does not mean growth held steady. The hole gets larger while the refill stays the same size. Even at 3,200, the loss is 1,280 − 1,600 − 300 = (620).

#### Misconception Repair

**Misconception 1: "High revenue growth validates unit economics."**

Kettle Box grew fast *and* recovered at most 80 cents per acquisition dollar. Growth shows that revenue is being added. It does not show what that revenue cost or how long it lasts. Every income statement line can be correctly recorded while this remains true.

**Misconception 2: "A company-wide average describes every cohort."**

Ledgerly sells bookkeeping software by subscription.

| Group | Last year | Same group, this year | NRR |
| --- | --- | --- | --- |
| Older cohort | 600 | 660 | **110%** |
| Newer cohort | 400 | 240 | **60%** |
| Company | 1,000 | 900 | **90%** |

No group behaves like the 90% company figure. One is expanding and the other is collapsing.

The average also depends on the mix. If last year's revenue had been 200 older and 800 newer, the same two rates would give (220 + 480) / 1,000 = **70%**. Always ask which cohorts are inside an average, and how large each one is.

---

### Exit Check (Production & Transfer)

> [!question] A new company: TidyDesk  
> TidyDesk sells office software by subscription. Contribution margin is 70%. Customers prepay for a year. Figures are in thousands of dollars.
>
| Cohort | Acquisition cost | 2024 revenue | 2025 revenue | 2026 revenue |
| --- | --- | --- | --- | --- |
| 2024 | 300 | 300 | 270 | 243 |
| 2025 | 900 |  | 600 | 300 |
| 2026 | 2,000 |  |  | 1,200 |
| **Total** |  | **300** | **870** | **1,743** |
>
> The chief executive says: "Revenue doubled, so our customer economics are proven."
>
> 1. Calculate 2026 revenue growth and NRR.
> 2. Does each of the 2024 and 2025 cohorts pay back? Assume each keeps its observed retention rate.
> 3. Acquisition stops in 2027. Predict revenue, assuming the 2026 cohort behaves like the 2025 cohort.
> 4. Would you expect operating cash flow in 2027 to be above or below operating profit? Explain.
> 5. In two or three sentences, explain to the chief executive why the claim fails.

> [!check]- Answer & Why  
> **1. Growth and NRR**  
> Growth = (1,743 − 870) / 870 ≈ **100%**.  
> NRR = (243 + 300) / (270 + 600) = 543 / 870 ≈ **62%**.  
> *Why:* NRR excludes the 2026 cohort and weights the other cohorts by their dollars. A simple average of 90% and 50% would wrongly give 70%.
>
> **2. Payback**  
> The **2024 cohort pays back** in its second year: contribution of 210 + 189 = 399, which exceeds 300.  
> The **2025 cohort never does** at 50% retention: lifetime revenue approaches 600 × 2 = 1,200, and 70% of that is 840, which is below 900.  
> *Why:* The newer cohort cost more relative to its first-year revenue *and* decays faster.
>
> **3. 2027 revenue**  
> (243 × 90%) + (300 × 50%) + (1,200 × 50%) = 218.7 + 150 + 600 = **968.7**, a fall of about **44%**.  
> *Why:* No new cohort arrives to cover the decay. The 2026 retention rate is an assumption, since that cohort has no second year yet.
>
> **4. Cash versus profit**  
> Expect operating cash flow **below** operating profit, other things equal. With no new customers and shrinking renewals, advance payments received are smaller than the prepaid revenue being earned, so deferred revenue falls.
>
> **5. The explanation**  
> "Our revenue doubled because we bought a much larger new cohort, while existing customers' revenue fell 38%. The 2024 cohort pays back, but the 2025 cohort does not on its current path, and we do not yet know how 2026 will behave."

---

### Retention Anchors

**Core primitives**

- **Customer cohort:** customers who started in the same period, followed with no newcomers added.
- **Net revenue retention:** this year's revenue from last year's customers, divided by their revenue last year.
- **New sales masking decay:** total revenue rises even though existing cohorts shrink.

**Causal edges**

- More acquisition spending → larger new cohorts → higher total revenue, **even if each cohort loses money**.
- NRR below 100% → a hole that must be refilled before any growth.
- Spending slows → less new revenue to cover decay → growth slows or reverses.
- Spending stops → profit may improve briefly while the revenue base shrinks.
- Deferred revenue shrinks → operating cash flow is pulled below profit.

**Boundary conditions**

- Decay alone does not prove bad economics. A shrinking cohort can still repay its cost.
- Judge payback with **contribution**, not revenue, and remember that overhead still has to be covered afterward.
- Young cohorts have short histories, so their lifetime value is an assumption.
- A cohort that joins partway through a year has a partial first year, which can distort comparisons.
- Ask four questions of any growth story: **What did each cohort cost? What does it keep? Does it pay back? What happens when spending slows?**
