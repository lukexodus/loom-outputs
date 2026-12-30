## Adding Versus Multiplying Over Time

### Advance Organizer

**Where you are:** Chapter 0, unit 4 of 56. In the last unit you compared two numbers by **subtracting** (the difference) or **dividing** (the ratio). Now you will apply both moves again and again to numbers that change over time.

**The problem this solves:** An outbreak (a burst of illness) has "only 40 cases." A health fund's costs rose "only a little" this year. Whether *only* is reassuring depends on **how** the number is growing, not just how big it is today.

> [!question] Entry Prediction  
> Two districts track their **total cases so far** of an illness. These are made-up teaching numbers.
>
> - **Riverside** has 100 cases and **adds 100** every week.
> - **Hillside** has 5 cases and **doubles** every week.
>
> Which has more cases after 10 weeks, and roughly how many times more? Write down a guess before opening the answer.

> [!check]- Answer & Why  
> **Hillside, with 5,120 cases against Riverside's 1,100**, which is about 4.7 times as many.
>
> Riverside: $100 + 10 \times 100 = 1{,}100$. Hillside: 5 doubled ten times is $5 \times 1{,}024 = 5{,}120$.
>
> Why it surprises people: Hillside starts 20 times smaller. But each doubling adds as many cases as the district *already has*, so its weekly increase keeps getting bigger. Riverside's increase never changes.

---

### Concrete-to-Abstract Model

#### Step 1: Watch the two districts

A **series** is a list of numbers in time order. For each district, compare every week with the week before, first by subtracting and then by dividing.

| Week | Riverside total | Minus last week | Divided by last week | Hillside total | Minus last week | Divided by last week |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 100 |  |  | 5 |  |  |
| 1 | 200 | **100** | 2 | 10 | 5 | **2** |
| 2 | 300 | **100** | 1.5 | 20 | 10 | **2** |
| 3 | 400 | **100** | 1.33 | 40 | 20 | **2** |
| 4 | 500 | **100** | 1.25 | 80 | 40 | **2** |
| 5 | 600 | **100** | 1.2 | 160 | 80 | **2** |
| 6 | 700 | **100** | 1.17 | 320 | 160 | **2** |
| 7 | 800 | **100** | 1.14 | 640 | 320 | **2** |
| 8 | 900 | **100** | 1.125 | 1,280 | 640 | **2** |

Each district has one column that never changes (in bold). That unchanging number is its **rule**.

#### Step 2: Name the two rules

A **rate per unit of time** says how much something changes in one chosen stretch of time, such as a day, week or year.

- Riverside's rate is **+100 cases per week**. You can check it over the whole period: $(900 - 100) \div 8 = 100$.
- Hillside has no single "cases per week" figure, because its weekly jumps run from 5 to 640. What stays fixed is its multiplier: **×2 per week**.

**Repeated multiplication** means applying the same multiplier at every time step:

$$
5 \times 2 \times 2 \times 2 = 5 \times 2^3 = 40
$$

The small raised 3 is shorthand for "use 2 as a multiplier three times."

| Rule | One step | After $n$ steps |
| --- | --- | --- |
| Constant addition | now + step | start $+\; n \times$ step |
| Constant multiplication | now × multiplier | start $\times$ multiplier$^n$ |

A percent change that repeats is multiplication. "Up 50% every week" means ×1.5 every week: 200, then 300, then 450. The added amount grows from 100 to 150.

#### Step 3: Ask how long it takes to double

**Doubling time** is how long a quantity takes to become twice as large.

| Doubling | Riverside (adding) | Hillside (multiplying) |
| --- | --- | --- |
| First | 100 → 200 takes **1 week** | 5 → 10 takes **1 week** |
| Second | 200 → 400 takes **2 weeks** | 10 → 20 takes **1 week** |
| Third | 400 → 800 takes **4 weeks** | 20 → 40 takes **1 week** |

Under constant multiplication, the doubling time **stays the same**. Under constant addition, it **keeps stretching**.

#### Step 4: See the two kinds of chart

An **axis** is the ruler along the edge of a chart.

- On an ordinary, or **linear**, axis, each equal step up **adds** the same amount (0, 200, 400, 600).
- On a **ratio** axis, also called a **log** axis, each equal step up **multiplies** by the same amount (5, 10, 20, 40). You do not need any special math to read it.

Both charts below show the same numbers from the table.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 335" role="img" aria-label="Riverside and Hillside plotted on a linear axis and on a ratio axis" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Same data, two axes (svg_diagram)</title>  
<rect x="0" y="0" width="720" height="335" fill="`#ffffff`" />  
<g font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="195" y="20" font-weight="bold">Linear axis (svg_diagram)</text>  
<text x="195" y="37" font-size="11">each step up adds 200</text>  
<text x="560" y="20" font-weight="bold">Ratio (log) axis</text>  
<text x="560" y="37" font-size="11">each step up multiplies by 2</text>  
</g>  
<g stroke="`#dddddd`" stroke-width="1">  
<path d="M55 290H335 M55 255.7H335 M55 221.4H335 M55 187.1H335 M55 152.9H335 M55 118.6H335 M55 84.3H335 M55 50H335" />  
<path d="M420 290H700 M420 260H700 M420 230H700 M420 200H700 M420 170H700 M420 140H700 M420 110H700 M420 80H700 M420 50H700" />  
</g>  
<g font-size="10" fill="`#333333`" text-anchor="end">  
<text x="49" y="293">0</text><text x="49" y="259">200</text><text x="49" y="225">400</text><text x="49" y="191">600</text><text x="49" y="156">800</text><text x="49" y="122">1,000</text><text x="49" y="88">1,200</text><text x="49" y="54">1,400</text>  
<text x="414" y="293">5</text><text x="414" y="263">10</text><text x="414" y="233">20</text><text x="414" y="203">40</text><text x="414" y="173">80</text><text x="414" y="143">160</text><text x="414" y="113">320</text><text x="414" y="83">640</text><text x="414" y="53">1,280</text>  
</g>  
<g font-size="10" fill="`#333333`" text-anchor="middle">  
<text x="55" y="306">0</text><text x="125" y="306">2</text><text x="195" y="306">4</text><text x="265" y="306">6</text><text x="335" y="306">8</text>  
<text x="420" y="306">0</text><text x="490" y="306">2</text><text x="560" y="306">4</text><text x="630" y="306">6</text><text x="700" y="306">8</text>  
<text x="195" y="324">week</text><text x="560" y="324">week</text>  
</g>  
<g fill="none" stroke-width="3">  
<polyline stroke="`#1f5fbf`" points="55,272.9 90,255.7 125,238.6 160,221.4 195,204.3 230,187.1 265,170 300,152.9 335,135.7" />  
<polyline stroke="`#c2410c`" stroke-dasharray="7 4" points="55,289.1 90,288.3 125,286.6 160,283.1 195,276.3 230,262.6 265,235.1 300,180.3 335,70.6" />  
<polyline stroke="`#1f5fbf`" points="420,160.3 455,130.3 490,112.8 525,100.3 560,90.7 595,82.8 630,76.1 665,70.3 700,65.2" />  
<polyline stroke="`#c2410c`" stroke-dasharray="7 4" points="420,290 455,260 490,230 525,200 560,170 595,140 630,110 665,80 700,50" />  
</g>  
<g font-size="12" font-weight="bold">  
<text x="62" y="200" fill="`#1f5fbf`">Riverside: adds</text>  
<text x="320" y="72" fill="`#c2410c`" text-anchor="end">Hillside: doubles</text>  
<text x="540" y="70" fill="`#1f5fbf`" text-anchor="middle">Riverside: adds</text>  
<text x="575" y="205" fill="`#c2410c`">Hillside: doubles</text>  
</g>  
</svg>

On the linear axis, Hillside hugs the floor for weeks and then shoots up. On the ratio axis, it is a **straight line the whole way**: the steady doubling was there from week 1.

#### Step 5: The invariant (what is always true)

```mermaid
flowchart TD
    A["Counts at equal time gaps"] --> B{"Subtract neighbors:<br/>same difference each time?"}
    B -->|Yes| C["Constant addition"]
    B -->|No| D{"Divide neighbors:<br/>same ratio each time?"}
    D -->|Yes| E["Constant multiplication"]
    D -->|No| F["Neither pure rule:<br/>do not extend blindly"]
    C --> G["Rising series<br/>Linear axis: straight<br/>Ratio axis: flattens"]
    E --> H["Rising series<br/>Linear axis: steepens<br/>Ratio axis: straight"]
```

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example

A clinic's total cases at the end of each week are **8, 12, 18, 27**. What should you expect at week 6 if the rule holds?

| Move | Result | Why this move |
| --- | --- | --- |
| 1. Check the time gaps | All one week | Unequal gaps would make neighbors unfair to compare. |
| 2. Subtract neighbors | 4, 6, 9 | The differences change, so this is not constant addition. |
| 3. Divide neighbors | 1.5, 1.5, 1.5 | The ratio holds, so the rule is ×1.5 per week. |
| 4. Extend to week 6 | 40.5, 60.75, **91.125** | Keep multiplying. Round only at the end, to about 91 people. |
| 5. Find the doubling time | 8 → 16 falls between weeks 1 and 2 | The total passes 16 after 12 and before 18, so doubling takes between 1 and 2 weeks. |
| 6. Picture the charts | Linear: steepens. Ratio: straight. | A fixed multiplier means equal steps up on a ratio axis. |

Compare this with someone who saw "8, then 12" and assumed +4 every week. They would forecast $8 + 6 \times 4 = 32$. The multiplying rule gives about 91, nearly **three times** as many.

#### Faded practice: you finish it

> [!question] Same start, different futures  
> Weekly totals at two clinics:
>
> - **Clinic P:** 10, 30, 50, 70
> - **Clinic Q:** 10, 30, 90, 270
>
> Clinic P is done for you: the differences are 20, 20, 20, so it follows constant addition.
>
> 1. Name Clinic Q's rule.
> 2. Forecast both clinics at week 5, assuming each rule holds.
> 3. How long does Clinic P take to go from 30 to 60, and then from 60 to 120?
> 4. Describe each series on a ratio axis.

> [!check]- Answer & Why
>
> 1. **×3 per week.** The ratios are 3, 3, 3, while the differences (20, 60, 180) keep growing.
> 2. P: $10 + 5 \times 20 = 110$. Q: $10 \times 3^5 = 2{,}430$.
> 3. P follows $10 + 20 \times \text{week}$. It reaches 30 at week 1, 60 at week 2.5 and 120 at week 5.5. The two doublings take **1.5 weeks** and then **3 weeks**. The same +20 is a smaller share of a bigger total.
> 4. Q is a **straight line**, because its multiplier is fixed. P **rises but flattens**, because its ratios shrink (3, then 1.67, then 1.4).
>
> The key lesson: P and Q agree on their first two numbers. **Two points alone cannot tell adding from multiplying.**

#### Misconception repair: "The numbers are small, so growth is slow"

**Why it feels right:** Hillside's first week added only 5 cases, while Riverside added 100. Five looks harmless.

**Why it is wrong:** *Size* and *speed of multiplying* are different things. Hillside was small **and** doubling. Its small early jumps were the start of the same rule that later added 640 cases in one week.

**What to do instead:**

1. Ask for several counts at equal time gaps.
2. Divide each by the one before.
3. If the ratio stays above 1 and roughly holds, find the doubling time, however small the counts are.

One jump does not establish a rule. In week 1, *both* districts had a ratio of 2. Only later weeks showed that Riverside's ratio was fading and Hillside's was not.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why does a quantity that keeps doubling eventually overtake one that keeps adding a fixed amount, even from a much smaller start?

> [!check]- Answer & Why  
> When you double, **the increase equals the current size**. As the quantity grows, its next increase grows too. Fixed addition gives the same increase every time. Sooner or later the doubling series' jump exceeds the fixed step, so it starts closing the gap, and it closes it faster at each step.
>
> A good answer mentions that the *increase itself* grows. "Doubling is faster" only restates the claim. The conclusion also assumes the doubling lasts long enough.

> [!question] 2. Judge a health-financing proposal  
> A health fund has 130 million to spend this year, and this **adds 10 million** every year. Its costs are 100 million this year and **rise 10%** every year.
>
> A proposer says: "After one year, we will still be 30 million ahead. The gap is holding, so the fund is safe."
>
> Is the proposer right? Show when, if ever, the picture changes.

> [!check]- Answer & Why  
> **Not right.** The year 1 figure is correct, but it does not last.
>
| Year | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Money | 130 | 140 | 150 | 160 | 170 | 180 | 190 | 200 | 210 |
| Costs | 100 | 110 | 121 | 133.1 | 146.4 | 161.1 | 177.2 | 194.9 | 214.4 |
| Gap | 30 | 30 | 29 | 26.9 | 23.6 | 18.9 | 12.8 | 5.1 | **−4.4** |
>
> Costs pass the money between years 7 and 8. The trap is that in year 1, 10% of 100 happens to equal the fixed 10 million. After that, 10% is taken from an ever larger cost, while the money still rises by only 10 million.
>
> This assumes both rules hold. A real proposal should be tested with other growth rates too.

> [!question] 3. Read a chart you have not seen  
> On a ratio axis, an outbreak's total forms a straight rising line: 50 cases on day 0, 100 on day 3 and 200 on day 6. What is the doubling time? What does the pattern give for day 12? Is the daily increase fixed?

> [!check]- Answer & Why  
> The doubling time is **3 days**. Day 9 gives 400 and day 12 gives **800**, if the pattern holds.
>
> The daily increase is **not** fixed. A straight line on a *ratio* axis means a fixed multiplier, so the added cases grow: +50 over the first three days, then +100 over the next three.

---

### Retention Anchors

**Core primitives**

- **Rate per unit of time:** change in one stretch of time, such as +100 per week.
- **Repeated multiplication:** start × multiplier$^n$.
- **Doubling time:** how long it takes to become twice as large.
- **Linear axis:** equal steps add. **Ratio (log) axis:** equal steps multiply.

**Causal edges**

- Fixed step → same increase every time → straight on a linear axis → doubling time stretches.
- Fixed multiplier above 1 → increase grows with size → straight on a ratio axis → doubling time stays the same.
- Held long enough, a multiplier above 1 overtakes any fixed step.

**Boundary conditions**

- The subtract and divide tests need **equal time gaps**.
- A multiplier between 0 and 1 means **shrinking**. A multiplier of 0.5 halves the quantity at each step.
- A ratio axis has **no zero**, and it can make explosive growth look calm. Read the axis numbers first.
- Doubling every 3 days is about ×1.26 per day, because $1.26^3 \approx 2$. It is *not* +33% per day.
- Real outbreaks **cannot multiply forever**, since there are only so many people. A forecast is an "if this rule holds" statement, not a promise.
