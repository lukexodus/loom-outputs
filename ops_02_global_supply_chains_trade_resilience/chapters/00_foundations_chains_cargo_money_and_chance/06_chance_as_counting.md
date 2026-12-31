## Chance as Counting

### Advance Organizer

**Where you are:** Chapter 0, Foundations, unit 6 of 45.

**What you bring:** You can add, subtract, multiply and divide. From ch00.it04, you can also take a percentage of a stated base and work out the yearly cost of money tied up in goods.

**The problem this solves:** Some costs are certain, such as the price on an invoice. Others may or may not happen, such as a flood that shuts a chip factory. To compare choices, you need a way to put a number on the uncertain ones, and you need to know what that number cannot tell you.

> [!question] Entry Prediction  
> Kestrel Audio, an invented speaker maker, buys its chips from a factory beside a river. Each year there is a 1-in-20 chance that a flood shuts the factory. A flood year costs Kestrel $2,000,000.
>
> The factory flooded **last year**. Commit to two answers:
>
> 1. Is the chance of a flood this year lower than, equal to, or higher than 1 in 20?
> 2. What single dollar amount will Kestrel lose to floods this year?

> [!check]- Answer & Why
>
> 1. **Equal, if flood conditions are unchanged.** "1-in-20" describes each year on its own. The river has no schedule and no memory of owing 19 quiet years.
> 2. **No single amount can be promised.** The loss will be $0 or $2,000,000. You may have thought of $100,000. That is a useful average, built below, but it is not an amount this year can produce.

### Concrete-to-Abstract Model

#### Step 1: The concrete case

All figures in this unit are illustrative. To understand "1 in 20," imagine living through the same kind of year 100 times, with the river and factory unchanged.

A **frequency** is a count of how often something happens. A 1-in-20 chance means that over very many years, about 5 in every 100 are flood years. As a percentage of all years, that is 5%, or 0.05.

The word "about" matters. One particular century might contain 3 flood years, or 8.

#### Step 2: See the count

Read the squares left to right, top to bottom. This is one possible century, chosen to have exactly 5 flood years.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="One hundred years with five flood years (svg_diagram)">  
<title>100 years at the riverside factory (svg_diagram)</title>  
<rect width="640" height="330" fill="`#ffffff`" />  
<g font-family="sans-serif" fill="`#1d2733`">  
<text x="20" y="24" font-size="15" font-weight="bold">100 years, one square each (svg_diagram)</text>  
<rect x="20" y="40" width="270" height="270" fill="url(#yr)" />  
<g fill="`#b3261e`"><rect x="182" y="40" width="24" height="24" /><rect x="209" y="40" width="24" height="24" /><rect x="20" y="148" width="24" height="24" /><rect x="155" y="202" width="24" height="24" /><rect x="74" y="283" width="24" height="24" /></g>  
<g fill="`#ffffff`" font-size="11" text-anchor="middle"><text x="194" y="56">7</text><text x="221" y="56">8</text><text x="32" y="164">41</text><text x="167" y="218">66</text><text x="86" y="299">93</text></g>  
<g font-size="13">  
<text x="320" y="60">Grey: quiet year, loss 0</text>  
<text x="320" y="84">Red: flood year, loss 2,000,000 USD</text>  
<text x="320" y="128">5 floods x 2,000,000 = 10,000,000</text>  
<text x="320" y="152">10,000,000 / 100 years = 100,000</text>  
<text x="320" y="176" font-weight="bold">No square loses 100,000.</text>  
<text x="320" y="226">Years 7 and 8: back to back</text>  
<text x="320" y="250">Years 9 to 40: no flood at all</text>  
</g>  
</g>  
</svg>

#### Step 3: The rule

The **expected cost** is the average yearly loss over very many years. You can get it without drawing the squares:

$$
\text{expected cost per year} = \text{chance per year} \times \text{loss if it happens}
$$

$$
0.05 \times \$2{,}000{,}000 = \$100{,}000
$$

"Expected" is a technical label here. It does **not** mean "the amount you should expect to see this year."

```mermaid
flowchart TD
    A["Chance each year: 1 in 20"] --> C["Expected cost: USD 100,000 per year"]
    B["Loss if it happens: USD 2,000,000"] --> C
    A --> D["Any one year: loss is 0 or USD 2,000,000"]
    B --> D
    C --> E["Use it to compare choices over the long run"]
    D --> F["Use it to test whether the firm survives a bad year"]
```

#### Step 4: Same average, very different bad year

Suppose Kestrel also faces storm damage to its sea cargo. It has $500,000 in cash available to absorb a shock.

| Event | Chance each year | Loss if it happens | Expected cost per year | Can $500,000 cover one event? |
| --- | --- | --- | --- | --- |
| Storm damages cargo | 1 in 2 | $200,000 | $100,000 | Yes |
| Flood shuts chip factory | 1 in 20 | $2,000,000 | $100,000 | No, $1,500,000 short |

A **rare but severe event** happens in few years but does great damage when it does. The two averages match, yet only the flood exceeds the cash available. An average hides how the loss is packaged: many modest hits or a few huge ones.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: is the cheaper chip the cheaper choice?

Kestrel buys 500,000 chips a year and compares two factories. In either case, a shutdown year costs it $2,000,000.

|  | Riverside factory | Hillside factory |
| --- | --- | --- |
| Price per chip | $4.00 | $4.10 |
| Chance of a shutdown each year | 1 in 20 | 1 in 100 |

**1. Find the certain yearly purchase cost.** You pay this in quiet and bad years alike.

- Riverside: $500{,}000 \times \$4.00 = \$2{,}000{,}000$
- Hillside: $500{,}000 \times \$4.10 = \$2{,}050{,}000$

**2. Find the expected loss.** This turns an uncertain event into a yearly average.

- Riverside: $0.05 \times \$2{,}000{,}000 = \$100{,}000$
- Hillside: $0.01 \times \$2{,}000{,}000 = \$20{,}000$

**3. Add them.** Both are now amounts per year.

- Riverside: **$2,100,000**
- Hillside: **$2,070,000**

**4. Interpret.** Hillside costs $30,000 less on average, despite its higher price. The lowest unit price did not give the lowest total here.

**5. Check the individual years.** In a quiet year, Riverside is $50,000 cheaper. In a shutdown year, Riverside costs $4,000,000 and Hillside $4,050,000. Hillside's advantage comes from having bad years less often, not from making them smaller.

#### Faded practice: should Kestrel keep spare chips?

Kestrel stays with Riverside and considers keeping spare chips in a warehouse away from the river.

- The spares are worth $400,000.
- Money tied up in them has an opportunity cost (what it could have earned elsewhere) of 12% a year.
- Storage costs $7,000 a year.
- With spares, a flood year's loss falls from $2,000,000 to $500,000, including the cost of replacing the chips used.

> [!question] Complete the steps
>
> 1. Yearly cost of the tied-up money: $\$400{,}000 \times \_\_\_ = \_\_\_$
> 2. Certain yearly cost of holding spares: $\_\_\_ + \$7{,}000 = \_\_\_$
> 3. Expected flood loss with spares: $\_\_\_ \times \_\_\_ = \_\_\_$
> 4. Yearly total with spares, compared with $100,000 without them: $\_\_\_$
> 5. In a quiet year, which choice cost less?

> [!check]- Answer & Why
>
> 1. $\$400{,}000 \times 0.12 = \$48{,}000$. The base of the percentage is the money tied up.
> 2. $\$48{,}000 + \$7{,}000 = \$55{,}000$. You pay this whether or not the river floods.
> 3. $0.05 \times \$500{,}000 = \$25{,}000$. The spares shrink the loss but do not change the chance of a flood.
> 4. $\$55{,}000 + \$25{,}000 = \$80{,}000$, which is $20,000 a year less than without spares.
> 5. **Going without spares.** It saved $55,000 that year. The spares still win on average, and they cut the flood-year cost from $2,000,000 to $555,000. That is still above Kestrel's $500,000 cash, so the gap is much smaller but not closed.

#### Misconception repair 1: "It flooded, so we are safe for 19 years"

**Wrong.** Count over 10,000 imagined years with unchanged conditions:

- About 500 are flood years.
- Look at the year after each of those 500.
- About 1 in 20 of those following years also floods, which is about **25 back-to-back pairs**.

The reverse is also true: 20 years do not guarantee a flood. Start with 100 separate 20-year periods. About 95 get through the first year dry, then 95% of those get through the second, and so on. After 20 years, only about **36 of the 100** have had no flood. The other 64 have had at least one.

#### Misconception repair 2: "Budget $100,000 and the flood is covered"

**Wrong.** Expected cost is not a yearly bill. Kestrel pays nothing for floods in a quiet year and $2,000,000 in a flood year. Saving $100,000 a year would take 20 years to reach that amount (ignoring interest), and the flood can arrive in year 1.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A manager says: "Our expected flood cost is only $100,000, and we have $500,000 in cash. We can easily handle a flood." In two or three sentences, explain the error.

> [!check]- Answer & Why  
> The $100,000 is an average that spreads rare flood losses across many mostly quiet years. When a flood actually happens, the loss arrives as $2,000,000, not as one twentieth of it. The $500,000 must be compared with the bad-year loss, so Kestrel is $1,500,000 short.

> [!question] 2. Apply it to a new proposal  
> A different firm is considering moving its chip purchases from an overseas factory to one in its home country. A director says the move "obviously lowers risk."
>
|  | Overseas | Home country |
| --- | --- | --- |
| Yearly purchase cost | $1,500,000 | $1,650,000 |
| Damaging event | Fire | Storm flooding |
| Chance each year | 1 in 50 | 1 in 10 |
| Loss if it happens | $3,000,000 | $1,200,000 |
>
> Compare the average yearly totals and the bad-year totals. Then judge the director's claim.

> [!check]- Answer & Why
>
|  | Overseas | Home country |
| --- | --- | --- |
| Expected loss | $0.02 \times \$3{,}000{,}000 = \$60{,}000$ | $0.10 \times \$1{,}200{,}000 = \$120{,}000$ |
| Average yearly total | $1,560,000 | $1,770,000 |
| Total in a year with the event | $4,500,000 | $2,850,000 |
>
> The claim is **too simple**. The home factory makes a bad year much less severe, but it has bad years more often, has twice the expected loss and costs $210,000 more per year on average. Whether to pay that depends on whether the firm could survive the overseas fire year. Being closer to home does not by itself tell you the chance or the size of a loss.

### Retention Anchors

**Core primitives**

- **Chance as frequency:** 1 in 20 means about 5 flood years per 100 over the very long run.
- **Expected cost:** chance per year × loss if it happens.
- **Rare but severe event:** low frequency, large loss.

**Causal edges**

- Lowering the chance of an event lowers expected cost.
- Lowering the loss per event lowers both expected cost and the damage in a bad year.
- Protection adds a certain cost, which you must add to the remaining expected loss.

**Boundary conditions**

- "Same chance every year, whatever happened last year" is an assumption. A damaged river wall could raise next year's chance, and a higher wall could lower it.
- Chances of rare events are hard to estimate because there are few examples to count. Try a higher and a lower figure and see whether your decision changes.
- Expected cost helps compare choices. It does not show whether you can survive the worst year, so check both.

**Next:** *Six Days in the Suez* moves from counting possible losses to examining what happens when an important sea route is blocked.
