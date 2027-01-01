## Payback and what it hides

### Advance Organizer

A vendor says, "This robot pays for itself in two years." By the end of this unit you can rebuild that number from the full list of gains and costs, and say what it leaves out.

**Prerequisites in one line each:**

- **Break-even:** a one-time cost is recovered bit by bit from the amount each unit saves or earns.
- **Uptime and effectiveness:** when one station in a chain stops, the chain can stop, and lost time becomes lost good output.
- **Volume, variety and changeovers:** a machine built for one product can lose its value when the product changes.

**Three new terms:**

| Term | Plain meaning |
| --- | --- |
| **Up-front cost** vs. **running cost** | Money paid once to get started, vs. money paid again every year of operation |
| **Yearly net cash flow** | Money gained in a year minus money spent or lost in that year, *compared with not doing the project* |
| **Payback period** | Time until the yearly net amounts add up to the up-front cost |

**Use this procedure** when someone proposes spending money now to gain money later: a robot, an inspection camera, new software. All figures here are invented for teaching and are before tax.

> [!question] Entry Prediction  
> A robot that loads trays of chips into testing machines costs $400,000. It replaces work that costs $200,000 a year in wages. The vendor says payback is $400{,}000 \div 200{,}000 = 2$ years.
>
> Do you expect the real payback to be shorter, the same or longer? Name two things the vendor's sum leaves out.

> [!check]- Answer & Why  
> **Most likely longer.** The price tag is rarely the whole up-front cost. The robot must be *integrated* (connected to the testers and factory software), staff must be trained, and production may stop during installation. Every year it also needs maintenance and support, and it will sometimes break down.
>
> Some omissions can work in the project's favour, such as fewer dropped trays. That is why you list both sides instead of just adding a safety margin.

### Conceptual Why + Worked Example

#### Why the steps work

Think of the up-front cost as a hole you dig on day one. Each year you shovel back only what is *left over*: gains minus running costs. Payback is the moment the hole is level again.

This is break-even with time in place of units. There, you divided a one-time cost by the saving per unit. Here, you divide it by the net saving per year.

```mermaid
flowchart TD
G["Yearly gains<br/>wages no longer paid, less scrap"] -->|add| N["Yearly net cash flow"]
R["Yearly running costs<br/>maintenance, fees, support, downtime"] -->|subtract| N
U["Up-front cost<br/>machine, integration, training, install stop"] -->|amount to recover| P["Payback period"]
N -->|rate of recovery| P
P -.->|does not show| X["Later years, total gain,<br/>timing inside the period, risk"]
```

#### The robot loader, fully priced

**Step 0: Fix the baseline.** The alternative is to keep loading by hand. Count only what *changes* compared with that.

**Step 1: Add the up-front costs.**

| Item | Amount | Why it counts |
| --- | --- | --- |
| Robot | $400,000 | The quoted price |
| Integration | $120,000 | It does nothing useful until connected |
| Training | $20,000 | Staff must learn to run and recover it |
| Earnings lost while the line stops for installation | $60,000 | Money the project causes you to lose |
| **Total** | **$600,000** |  |

**Step 2: Add the yearly gains.**

| Item | Amount | Why it counts |
| --- | --- | --- |
| Wages no longer paid | $200,000 | This money really stops leaving |
| Fewer dropped trays (less scrap, meaning ruined product) | $30,000 | A gain the vendor's sum missed |
| **Total** | **$230,000** |  |

**Step 3: Add the yearly running costs.**

| Item | Amount | Why it counts |
| --- | --- | --- |
| Maintenance and spare parts | $35,000 | Moving parts wear out |
| Software fee | $10,000 | Charged every year |
| Technician time | $25,000 | New work the robot creates |
| Downtime: 40 extra hours × $1,000 per hour | $40,000 | Stops beyond what hand loading caused, where output is never made up |
| **Total** | **$110,000** |  |

**Step 4: Find the yearly net cash flow.** Subtract, because running costs eat into the gains before anything goes back in the hole.

$$
230{,}000 - 110{,}000 = 120{,}000 \text{ per year}
$$

**Step 5: Divide.** This shortcut works because every year is assumed to be the same.

$$
\text{payback} = \frac{\text{up-front cost}}{\text{yearly net cash flow}} = \frac{600{,}000}{120{,}000} = 5 \text{ years}
$$

The vendor said 2 years. The full count says 5. **Labor saved is one line in the ledger, not the whole return.**

#### When the years are not equal

New equipment often starts badly while people learn its faults. Suppose year 1 nets only $60,000, and later years net $120,000. Now keep a running total instead of dividing once.

| End of year | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Net that year (thousands) | −600 | +60 | +120 | +120 | +120 | +120 | +120 |
| Running total (thousands) | −600 | −540 | −420 | −300 | −180 | −60 | +60 |

The total crosses zero during year 6. It needs 60 of that year's 120, which is half a year, so payback is **5.5 years**. This assumes money arrives evenly through the year.

#### What payback hides

Now compare the robot (**A**, using the steady 5-year case) with a smaller option (**B**): a powered lifting aid, with a person still doing the loading.

| Option | Up-front | Yearly net | Payback |
| --- | --- | --- | --- |
| A: robot | $600,000 | $120,000 | 5 years |
| B: person plus lifting aid | $150,000 | $50,000 | 3 years |

B pays back sooner. Assume both are useful only as long as the current tray design stays in use, and follow the running totals.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" width="100%" role="img" font-family="sans-serif" font-size="13">  
<title>Running cash totals for options A and B (svg_diagram)</title>  
<text x="60" y="20" fill="currentColor" font-weight="bold">Running total, thousands (svg_diagram)</text>  
<line x1="60" y1="40" x2="60" y2="295" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="170" x2="580" y2="170" stroke="currentColor" stroke-width="1" stroke-opacity="0.6" />  
<text x="52" y="54" fill="currentColor" text-anchor="end">+600</text>  
<text x="52" y="174" fill="currentColor" text-anchor="end">0</text>  
<text x="52" y="294" fill="currentColor" text-anchor="end">−600</text>  
<line x1="60" y1="290" x2="580" y2="50" stroke="`#3b7ddd`" stroke-width="3" />  
<line x1="60" y1="200" x2="580" y2="100" stroke="`#e07b24`" stroke-width="3" stroke-dasharray="8 5" />  
<circle cx="216" cy="170" r="5" fill="`#e07b24`" />  
<circle cx="320" cy="170" r="5" fill="`#3b7ddd`" />  
<circle cx="394" cy="136" r="5" fill="currentColor" />  
<text x="212" y="158" fill="currentColor" text-anchor="end">B pays back: year 3</text>  
<text x="328" y="190" fill="currentColor">A pays back: year 5</text>  
<text x="384" y="120" fill="currentColor" text-anchor="end">equal totals: year 6.4</text>  
<text x="500" y="45" fill="currentColor" text-anchor="end">A (solid): robot</text>  
<text x="478" y="140" fill="currentColor">B (dashed): aid</text>  
<text x="60" y="310" fill="currentColor" text-anchor="middle">0</text>  
<text x="164" y="310" fill="currentColor" text-anchor="middle">2</text>  
<text x="268" y="310" fill="currentColor" text-anchor="middle">4</text>  
<text x="372" y="310" fill="currentColor" text-anchor="middle">6</text>  
<text x="476" y="310" fill="currentColor" text-anchor="middle">8</text>  
<text x="580" y="310" fill="currentColor" text-anchor="middle">10</text>  
<text x="320" y="332" fill="currentColor" text-anchor="middle">years of operation</text>  
</svg>

The **flip point** is where the two totals match. Working in thousands, with $L$ as years of use:

$$
120L - 600 = 50L - 150 \quad\Rightarrow\quad 70L = 450 \quad\Rightarrow\quad L \approx 6.4
$$

If the tray design lasts 10 years, A ends at +$600,000 and B at +$350,000. If it lasts 5 years, A ends at $0 and B at +$100,000. **The shortest payback is not automatically the best investment**, and neither is full automation.

Payback does not show:

- **What happens after the payback date**, including how long the gains continue.
- **How large the total gain is.**
- **When money arrives inside the period.** A dollar in year 1 and a dollar in year 4 count the same.
- **How uncertain the estimates are**, or whether you can change course later.

### Faded Example

A factory considers cameras that photograph chips and flag flaws, replacing inspection by eye. A *false alarm* is a good chip flagged as bad, which someone must re-check.

> [!question] Complete steps 2 to 6  
> **Step 1 (done): up-front cost.** Cameras $300,000 + integration $90,000 + training $15,000 + installation stop $45,000 = **$450,000**.
>
> **Step 2: yearly gains.** Inspector wages no longer paid: $150,000. Fewer bad chips reaching costly assembly: $60,000. Total = ______
>
> **Step 3: yearly running costs.** Maintenance $30,000, software $12,000, re-checking false alarms $18,000, 30 extra downtime hours at $1,000 each. Total = ______
>
> **Step 4:** yearly net cash flow = ______
>
> **Step 5:** payback = ______
>
> **Step 6:** The chips will be redesigned after 4 years, making this system useless. What is the total result, and why does payback alone not show it?

> [!check]- Answer & Why  
> **Step 2:** $210,000. Catching flaws early is a real gain, separate from wages.
>
> **Step 3:** $30 + 12 + 18 + 30 = 90$ thousand, so $90,000. False alarms and downtime are costs even if no vendor invoice names them.
>
> **Step 4:** $210{,}000 - 90{,}000 = 120{,}000$ per year.
>
> **Step 5:** $450{,}000 \div 120{,}000 = 3.75$ years.
>
> **Step 6:** $4 \times 120{,}000 - 450{,}000 = +30{,}000$. It does pay back, but with only a quarter of a year to spare. "3.75 years" says nothing about when the gains end. A modest shortfall in the yearly net would turn this into a loss.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Yearly net is zero or negative | The hole never fills; dividing gives a meaningless answer | State "never pays back" |
| Years differ (slow start, major repair) | One division hides the pattern | Keep a running total |
| Useful life is shorter than payback | The money is not recovered | Check life before quoting payback |
| Workers move to other tasks and stay on the payroll | "Labor saved" may save no money | Count it only if it avoids a real cost or adds real earnings |
| Stopped output can be caught up later | Charging all lost sales overstates downtime cost | Count the actual catch-up cost, such as overtime |
| Gains come from an untested simulation | A precise-looking payback rests on a guess | Ask for checks against real conditions the model was not tuned on |

The last row matters for a **digital twin**, a computer model of equipment that is updated with live data. Live data does not supply a cause of failure that the model leaves out. Its promised savings remain claims until tested.

A payback can also turn negative *after* its date if the equipment later needs a large repair or costs money to remove. Keep the running total going to the end of the equipment's life.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: The lights-out pitch  
> A vendor proposes a *lights-out* (no staff on the floor) chip-packaging line: "$2,000,000 of equipment replaces $1,000,000 of yearly wages. Payback in 2 years."
>
> You find these additional facts:
>
> - Integration: $500,000. Training plus installation stop: $300,000.
> - Less handling damage: gains $100,000 a year.
> - Maintenance $200,000, software $50,000 and remote engineers $150,000 a year.
> - 200 extra downtime hours a year at $1,500 each.
> - Year 1 net is only half that of a normal year.
> - The product is expected to be replaced after 6 years, and the line cannot be reused.
>
> Find the payback period and say what follows.

> [!check]- Answer & Why  
> **Up-front:** $2{,}000{,}000 + 500{,}000 + 300{,}000 = 2{,}800{,}000$.
>
> **Gains:** $1{,}000{,}000 + 100{,}000 = 1{,}100{,}000$.
>
> **Running:** $200{,}000 + 50{,}000 + 150{,}000 + (200 \times 1{,}500) = 700{,}000$.
>
> **Net:** $400,000 in a normal year and $200,000 in year 1.
>
> **Payback:** after year 1, $2,600,000 remains. That takes $2{,}600{,}000 \div 400{,}000 = 6.5$ more years, for **7.5 years** in total.
>
> **What follows:** at year 6 the running total is $-2{,}800{,}000 + 200{,}000 + 5 \times 400{,}000 = -600{,}000$. On these estimates the line never recovers its cost within its useful life. "Replaces $1,000,000 of wages" was true as an input and badly incomplete as a return.

> [!question] Problem 2: Transfer to a software purchase  
> A plant can buy one of two things to reduce pump failures.
>
> - **Spare-pump kit:** $30,000 up-front, nets $15,000 a year, useful for 3 years.
> - **Digital twin:** $240,000 up-front, $40,000 yearly running cost, useful for 10 years. The seller says it will avoid 100 downtime hours a year, at $1,000 each. This has not been tested at this plant.
>
> (a) Compare payback and lifetime totals using the seller's claim. (b) What happens if only 40 hours are avoided? (c) How many hours must it avoid to pay back within 6 years? (d) What would you want to know before preferring the twin?

> [!check]- Answer & Why  
> **(a)** Kit: $30 \div 15 = 2$ years, total $3 \times 15 - 30 = +15$ thousand. Twin: net $100 - 40 = 60$ thousand a year, payback $240 \div 60 = 4$ years, total $10 \times 60 - 240 = +360$ thousand. The kit pays back sooner, but the twin gains far more *if the claim holds*. The kit's total covers 3 years and the twin's covers 10. Even buying the kit again every 3 years would not close the gap: each purchase adds only $15,000.
>
> **(b)** Net $40 - 40 = 0$. It never pays back.
>
> **(c)** It needs a net of at least $240 \div 6 = 40$ thousand a year. Gains must then be $40 + 40 = 80$ thousand, so **at least 80 hours**.
>
> **(d)** Evidence that the twin predicts failures at this plant: which failure causes its model includes, and how it performed on real data it was not tuned on. The decision depends heavily on the hours avoided, and payback cannot tell you whether that number is believable.

### Retention Anchors

**Decision triggers**

- You hear "pays for itself in N years": ask *"Which costs, which gains, compared with what?"*
- You see only price divided by wages: rebuild both sides of the ledger.
- You are comparing paybacks: also compare useful lives and running totals.

**Invariants**

- Up-front cost is recovered only by what remains after yearly running costs.
- Equal years: divide. Unequal years: keep a running total.
- No positive net means no payback.

**Common error traps**

- Treating wages saved as the return.
- Forgetting integration, installation stops, maintenance or downtime.
- Counting the same loss twice, for example charging an installation stop both up-front and as yearly downtime.
- Choosing the shortest payback without looking beyond it.
- Trusting a precise result built from untested inputs.

**One sentence to keep:** Payback tells you *how soon the money comes back on your estimates*, not how much you gain afterward or how likely those estimates are.
