## Better Than What? Two Job Offers and a Do-Nothing Option

### Advance Organizer

A friend texts you: "Offer A pays $6,000 more than Offer B. Easy call, right?"

You can't tell yet. Offer A might mean two extra hours on a bus every day. And your friend hasn't said what happens if they take neither job.

**Goal.** By the end, you can turn options with different kinds of terms into one number each, then say how much better each one is than doing nothing new.

**What you need.** Only basic arithmetic and reading a simple table: you will multiply, add, subtract and compare rows.

**When to use this.** Use it when you are choosing whether to accept something, the options differ in more than one way, and you could also say no to all of them. Job offers, supplier contracts and a proposed role change in a reorganization all fit.

Two ideas do the work:

- **Money-equivalent scoring** means expressing every term in money, including terms nobody pays you for, and adding them into one score.
- **Gain over a fallback** means an option's score minus the score of your **fallback**, which is what you actually have if you say no to the new offers.

---

> [!question] Entry Prediction  
> Priya has a job and two offers. She can also turn both down and stay.
>
| Term | Stay (do nothing) | Offer A | Offer B |
| --- | --- | --- | --- |
| Yearly salary | $70,000 | $78,000 | $72,000 |
| Remote days per week | 1 | 0 | 2 |
| Commute, each way | 30 min | 60 min | 30 min |
>
> Without calculating, which offer would you take? Roughly how many dollars a year better than staying is it?

> [!check]- Answer & Why  
> With the values Priya places on her time (shown below), **Offer B** comes out about **$4,920** a year better than staying. Offer A, despite paying $8,000 more than her current job, is only **$480** better.
>
> The tempting shortcut is to compare salaries. It fails because salary is only one of the things she receives or gives up. A's extra pay is mostly used up by longer travel, more office days and the loss of her remote day.

---

### Conceptual Why + Worked Example

#### Why put everything in money?

You can't subtract "one hour on a train" from "$8,000". They are in different units. An **exchange rate** fixes this: it is a stated price for one unit of a term, such as "one hour of commuting costs me $20".

"But nobody put a price on my commute." Correct, so you set one. Ask what you would trade:

- "What is the most yearly pay I would give up for one remote day a week?" If $1,000 is an easy yes, $3,000 is a clear no, and $2,000 is where you hesitate, your rate is about $2,000.
- "What is the most I would pay to remove one hour of commuting?" That is your rate per commute hour.

A term without a price tag can still be compared. Leaving it out is not neutral either. **Ignoring a term is the same as pricing it at $0**, which says you don't care about it at all.

#### The procedure

```mermaid
flowchart TD
    A["1. List every option, including do-nothing"] --> B["2. List every term that differs"]
    B --> C["3. Write one exchange rate per term"]
    C --> D["4. Score each option in dollars per year"]
    D --> E["5. Gain = option score minus fallback score"]
    E --> F{"Is the gain above zero?"}
    F -->|Yes| G["The option beats your fallback"]
    F -->|No| H["The fallback is as good or better"]
```

#### Worked example: Priya

**Step 1. List the options, including do-nothing.** Stay, Offer A, Offer B.  
*Why:* "Stay" has a salary, a commute and a remote day of its own. It is not worth zero.

**Step 2. List the terms that differ.** Salary, commute time, remote days.  
*Why:* A term that is identical everywhere would add the same amount to every score and could not change any gain.

**Step 3. Write the rates before scoring.** These are Priya's own:

- Salary counts dollar for dollar (before tax, for all three).
- One hour of commuting costs her $20.
- One remote day per week is worth $2,000 a year to her, for the quiet and the home flexibility. This does **not** include travel time saved, which the commute line already counts.
- She works 46 weeks a year.

*Why first:* if you pick rates after seeing the totals, it is easy to nudge them until your favorite wins.

**Step 4. Score each option.** First turn the commute into yearly hours. For Offer A, 60 minutes each way is 2 hours per office day:

$$
2 \text{ hours} \times 5 \text{ office days} \times 46 \text{ weeks} = 460 \text{ hours per year}
$$

Then apply the rates:

$$
\text{score} = \text{salary} - \text{commute cost} + \text{remote-day value}
$$

| Line | Stay | Offer A | Offer B |
| --- | --- | --- | --- |
| Salary | 70,000 | 78,000 | 72,000 |
| Office days per week | 4 | 5 | 3 |
| Commute hours per office day | 1 | 2 | 1 |
| Commute hours per year | 184 | 460 | 138 |
| Commute cost (hours × 20) | −3,680 | −9,200 | −2,760 |
| Remote value (days × 2,000) | +2,000 | 0 | +4,000 |
| **Score** | **68,320** | **68,800** | **73,240** |

*Why subtract one line and add another:* commuting takes something from Priya, and a remote day gives her something.

**Step 5. Subtract the fallback's score.**

$$
\text{gain} = \text{score of the option} - \text{score of the fallback}
$$

- Offer A: 68,800 − 68,320 = **+480**
- Offer B: 73,240 − 68,320 = **+4,920**

*Why:* Priya would not get Offer B in place of nothing. She would get it in place of her current job, so only the difference is new to her.

#### See the gain as a distance

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 680 220" role="img" aria-label="Number line of yearly scores showing gain as distance from the Stay score (svg_diagram)" width="100%">  
<title>Gain is the distance from the fallback (svg_diagram)</title>  
<text x="340" y="20" text-anchor="middle" font-size="14" font-weight="bold" fill="currentColor">Yearly score in dollars (svg_diagram)</text>  
<line x1="72" y1="42" x2="72" y2="200" stroke="currentColor" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="40" y1="110" x2="640" y2="110" stroke="currentColor" stroke-width="2" />  
<line x1="72" y1="70" x2="564" y2="70" stroke="`#2f80ed`" stroke-width="3" />  
<line x1="564" y1="62" x2="564" y2="104" stroke="`#2f80ed`" stroke-width="2" />  
<text x="318" y="58" text-anchor="middle" font-size="13" fill="currentColor">Gain of B over Stay: +4,920</text>  
<circle cx="72" cy="110" r="6" fill="currentColor" />  
<circle cx="120" cy="110" r="6" fill="`#e8833a`" />  
<circle cx="564" cy="110" r="6" fill="`#2f80ed`" />  
<text x="68" y="134" text-anchor="end" font-size="13" fill="currentColor">Stay</text>  
<text x="66" y="150" text-anchor="end" font-size="12" fill="currentColor">68,320</text>  
<text x="126" y="134" font-size="13" fill="currentColor">A: 68,800</text>  
<text x="564" y="134" text-anchor="middle" font-size="13" fill="currentColor">B: 73,240</text>  
<line x1="72" y1="180" x2="120" y2="180" stroke="`#e8833a`" stroke-width="3" />  
<line x1="120" y1="118" x2="120" y2="186" stroke="`#e8833a`" stroke-width="1.5" />  
<text x="130" y="185" font-size="13" fill="currentColor">Gain of A over Stay: +480</text>  
</svg>

The dashed line is "stay". An option to its right adds something. An option to its left would make Priya worse off, however large its salary.

Subtracting the same fallback score from every offer never changes which offer ranks higher. It tells you two other things: **whether** any offer is worth taking, and **by how much**.

---

### Faded Example

Daniel is offered a 15% raise. His rates: a commute hour costs $15, a remote day per week is worth $2,500 a year, and he works 48 weeks.

| Line | Stay | Offer C | Offer D |
| --- | --- | --- | --- |
| Salary | 60,000 | 69,000 | 64,000 |
| Remote days per week | 3 | 0 | 2 |
| Commute, each way | 30 min | 45 min | 30 min |
| Commute hours per year | 96 | 360 | ____ |
| Commute cost | −1,440 | −5,400 | ____ |
| Remote value | +7,500 | ____ | ____ |
| Score | 66,060 | ____ | ____ |
| Gain | 0 | ____ | ____ |

> [!question] Fill the blanks  
> Complete Offers C and D. What should Daniel do on these numbers?

> [!check]- Answer & Why  
> **Offer C**
>
> - Remote value: 0 × 2,500 = **0**
> - Score: 69,000 − 5,400 + 0 = **63,600**
> - Gain: 63,600 − 66,060 = **−2,460**
>
> **Offer D**
>
> - Commute hours: 1 hour per office day × 3 office days × 48 weeks = **144**
> - Commute cost: 144 × 15 = **−2,160**
> - Remote value: 2 × 2,500 = **+5,000**
> - Score: 64,000 − 2,160 + 5,000 = **66,840**
> - Gain: 66,840 − 66,060 = **+780**
>
> **Decision:** D is the only offer that beats staying, and only modestly. C's 15% raise is a loss for Daniel, because he would give up three remote days and spend far more time traveling. A negative gain means "turn it down as it stands".

---

### Boundary Conditions & Failure Modes

The method is only as good as what you put into it. Watch for these.

| Where it breaks | What goes wrong | What to do |
| --- | --- | --- |
| **Counting a benefit twice** | Your remote-day rate already includes travel saved, and you also reduce commute hours | Decide which line holds each benefit |
| **Rates that change with amount** | Your first remote day may matter far more than your fourth | Price each step, for example $4,000 for the first day and $2,000 for the second |
| **Pass-or-fail terms** | No salary makes up for a schedule that stops you collecting your child, or a job you find unethical | Remove options that fail, then score the rest |
| **Wrong fallback** | Your current job ends next month, so "stay" is not available | Score what you would really have after saying no |
| **A missing term** | Travel fares, vacation days or insurance differ but have no line | Add a line and a rate for each |
| **Uncertain terms** | A bonus might not be paid | This method treats every term as known; do not count a "maybe" as a sure thing |
| **The other side** | A high score for you does not mean the employer will agree to those terms | Read the score as value to **you** only |

#### Stress-test a small gain

Priya's rate of $20 per commute hour is a judgment, not a measurement. Change it to $25 and recalculate:

| Gain over Stay | At $20 per hour | At $25 per hour |
| --- | --- | --- |
| Offer A | +480 | **−900** |
| Offer B | +4,920 | +5,150 |

A flips from slightly better than staying to worse. B stays well ahead. When a modest change in a rate reverses the answer, treat the result as **too close to call on these numbers**, and think harder about that rate before deciding.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Lena works 45 weeks a year. A commute hour costs her $12, and a remote day per week is worth $1,500 a year. She says she would give up to $250 of yearly pay to keep one vacation day.
>
| Term | Stay | Offer E | Offer F |
| --- | --- | --- | --- |
| Salary | $52,000 | $58,000 | $54,000 |
| Remote days per week | 1 | 0 | 3 |
| Commute, each way | 20 min | 75 min | 40 min |
| Vacation days | 20 | 20 | 15 |
>
> Find each offer's gain. What should she do? What should she do if Offer E were the only offer?

> [!check]- Answer & Why  
> Use Stay's 20 vacation days as the starting point, so only the difference is priced.
>
| Line | Stay | Offer E | Offer F |
| --- | --- | --- | --- |
| Commute hours per year | 120 | 562.5 | 120 |
| Salary | 52,000 | 58,000 | 54,000 |
| Commute cost | −1,440 | −6,750 | −1,440 |
| Remote value | +1,500 | 0 | +4,500 |
| Vacation difference | 0 | 0 | −1,250 |
| **Score** | **52,060** | **51,250** | **55,810** |
| **Gain** | **0** | **−810** | **+3,750** |
>
> She should take **F**. If E were the only offer, she should **stay**, even though E pays $6,000 more.
>
> **Why the vacation line matters:** her trade-off statement is an exchange rate ($250 per day). Leaving it out would price those five days at zero and overstate F's gain by $1,250.

> [!question] Transfer: a new setting  
> A bakery owner can keep her current flour supplier or switch. A late delivery costs her $300 in disruption. Each day beyond 30 that she has to pay a bill is worth $20 a year to her, and each day fewer costs $20. Take the delivery counts as known.
>
| Term | Keep current | Supplier X | Supplier Y |
| --- | --- | --- | --- |
| Yearly flour price | $24,000 | $22,500 | $24,600 |
| Late deliveries per year | 4 | 12 | 1 |
| Days allowed to pay | 30 | 15 | 60 |
>
> Which choice is best, and what is each switch's gain?

> [!check]- Answer & Why  
> Here the price is money going **out**, so it enters the score as a negative. A higher score is still better.
>
> - **Keep:** −24,000 − 1,200 + 0 = **−25,200**
> - **X:** −22,500 − 3,600 − 300 = **−26,400**, a gain of **−1,200**
> - **Y:** −24,600 − 300 + 600 = **−24,300**, a gain of **+900**
>
> **Switch to Y.** It has the highest price and is still the best choice. X's $1,500 price saving is more than wiped out by extra late deliveries and faster payment.
>
> **Why a negative score is fine:** the decision rests on the difference from the fallback. −24,300 is 900 better than −25,200.

---

### Retention Anchors

**Decision triggers**

- "This one pays more" → Ask: what else differs?
- "This is a good offer" → Ask: **better than what?**
- "You can't put a number on that" → Ask: how much would I give up to get it or avoid it?

**Invariants**

- The fallback gets scored with the same terms and rates as every offer.
- The fallback's gain over itself is zero, but its score usually is not.
- Gain = option score − fallback score.

**Error traps**

- Comparing headline numbers only.
- Dropping a term because it has no price tag.
- Choosing rates after seeing which option is winning.
- Counting the same benefit on two lines.
- Trusting a tiny gain without changing a rate to see whether it survives.

**Coming next:** *Pricing a Maybe: Should the Freelancer Sue?* takes up what to do when an option's result is not known in advance.
