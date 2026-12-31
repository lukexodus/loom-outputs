## With or Without: The Automation Case That Counted Wrong

### Advance Organizer

A **capex case** is the argument for spending money on long-lived assets (capex is short for capital expenditure). You can already value a stream of cash: discount each year's amount at the required return, add the results, and subtract the price paid today to get **net present value (NPV)**. You also know that profit is not cash, because profit and money can be recorded at different times.

This unit answers the question that comes before any discounting: **which cash belongs to the project?** Get that wrong and every later calculation is precise and wrong.

| You already have | This unit adds | Next unit |
| --- | --- | --- |
| How to value a stream of cash | Which stream to value | Harder items that are easy to miscount |

---

A distributor picks orders by hand in its warehouse. It could buy an automation system for **€3,200k** (k means thousand). The analyst's memo says:

> "The warehouse generated €1,000k of cash last year. With automation we forecast €1,700k, €1,850k, €2,000k and €2,150k over the next four years. Discounting the improvement over last year gives NPV = −€324.38k. **Reject.**"

Assumptions used throughout: a 10% required return, cash arrives at each year's end, no tax, customers and suppliers are paid in the year of the sale or cost, and nothing is counted after Year 4.

> [!question] Entry Prediction  
> Is "reject" safe? Before reading on, name the one forecast you would demand from the analyst.

> [!check]- Answer & Why  
> You need the forecast of what the warehouse earns over the same four years **if the system is not bought**. The memo assumes, without saying so, that last year's €1,000k would repeat unchanged. The two decimal places in −€324.38k do nothing to test that assumption. This is false precision.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one warehouse, two futures

The board cannot choose "last year." It can choose between two futures.

- **With automation:** robots move goods, fewer manual shifts are needed, and next-day orders go out on time.
- **Without automation:** pay rises continue, old equipment breaks more often, and some customers leave for faster suppliers.

<!-- tapestry-visual:start id=ch02.it01.v1 -->
![A warehouse today forks into two side-by-side futures, one with robots and one left to age. Differences between them are highlighted, while the identical rent is greyed out.](Attachments/ch02_it01_v1.jpg)
*Compare Future A with Future B. Future B is not a snapshot of today.*
<!-- tapestry-visual:end id=ch02.it01.v1 -->

In the picture, **Future B: left alone** has a life of its own: it gets worse even though nobody "does" anything. Only the **differences** between the two futures are caused by the decision. The rent is paid in both, so it **cancels**.

#### Representational: build the case (worked example)

**Step 1. Name both futures.** *Why:* a project's effect is a gap, and a gap needs two sides.

**Step 2. Forecast each future separately, in cash.** *Why:* if you jump straight to "savings," hidden assumptions about the other future slip in. Cash out includes €600k of rent in both.

| €k | Today | Year 1 | Year 2 | Year 3 | Year 4 |
| --- | --- | --- | --- | --- | --- |
| **With:** cash in |  | 5,200 | 5,400 | 5,600 | 5,800 |
| **With:** cash out |  | 3,500 | 3,550 | 3,600 | 3,650 |
| **With: net** |  | **1,700** | **1,850** | **2,000** | **2,150** |
| **Without:** cash in | 5,000 | 5,100 | 5,050 | 4,950 | 4,850 |
| **Without:** cash out | 4,000 | 4,100 | 4,220 | 4,350 | 4,500 |
| **Without: net** | **1,000** | **1,000** | **830** | **600** | **350** |

**Step 3. Subtract without from with, year by year.** *Why:* whatever happens in both futures drops out.

| €k | Year 1 | Year 2 | Year 3 | Year 4 |
| --- | --- | --- | --- | --- |
| With minus **without** (correct) | 700 | 1,020 | 1,400 | 1,800 |
| With minus **today** (memo) | 700 | 850 | 1,000 | 1,150 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 370" role="img" style="max-width:100%;height:auto">  
<title>Two different gaps from the same forecast (svg_diagram)</title>  
<text x="20" y="22" font-size="15" font-weight="bold" fill="currentColor">Net cash, €k: two different gaps (svg_diagram)</text>  
<line x1="90" y1="300" x2="570" y2="300" stroke="currentColor" stroke-width="1" />  
<polyline points="90,181.8 570,181.8" fill="none" stroke="`#888888`" stroke-width="2" stroke-dasharray="3 5" />  
<polyline points="90,181.8 210,99.1 330,81.4 450,63.6 570,45.9" fill="none" stroke="`#2878b5`" stroke-width="3" />  
<polyline points="90,181.8 210,181.8 330,201.9 450,229.1 570,258.6" fill="none" stroke="`#c8553d`" stroke-width="3" stroke-dasharray="10 4" />  
<text x="82" y="186" font-size="13" text-anchor="end" fill="currentColor">1,000</text>  
<text x="570" y="38" font-size="13" text-anchor="middle" fill="currentColor">2,150</text>  
<text x="570" y="278" font-size="13" text-anchor="middle" fill="currentColor">350</text>  
<path d="M582 45.9 H592 V181.8 H582" fill="none" stroke="`#888888`" stroke-width="2" />  
<text x="598" y="112" font-size="13" fill="currentColor">Memo: 1,150</text>  
<path d="M684 45.9 H694 V258.6 H582" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="688" y="280" font-size="13" text-anchor="end" fill="currentColor">Correct: 1,800</text>  
<text x="90" y="320" font-size="13" text-anchor="middle" fill="currentColor">Today</text>  
<text x="210" y="320" font-size="13" text-anchor="middle" fill="currentColor">Year 1</text>  
<text x="330" y="320" font-size="13" text-anchor="middle" fill="currentColor">Year 2</text>  
<text x="450" y="320" font-size="13" text-anchor="middle" fill="currentColor">Year 3</text>  
<text x="570" y="320" font-size="13" text-anchor="middle" fill="currentColor">Year 4</text>  
<line x1="90" y1="350" x2="125" y2="350" stroke="`#2878b5`" stroke-width="3" />  
<text x="132" y="355" font-size="13" fill="currentColor">With automation</text>  
<line x1="280" y1="350" x2="315" y2="350" stroke="`#c8553d`" stroke-width="3" stroke-dasharray="10 4" />  
<text x="322" y="355" font-size="13" fill="currentColor">Without</text>  
<line x1="420" y1="350" x2="455" y2="350" stroke="`#888888`" stroke-width="2" stroke-dasharray="3 5" />  
<text x="462" y="355" font-size="13" fill="currentColor">Today held flat</text>  
</svg>

**Step 4. Discount the differences.** *Why:* the value of the decision is the value of what the decision changes. The €3,200k outlay is also a difference: it is paid in one future and not the other.

| €k | Year 1 | Year 2 | Year 3 | Year 4 | Total present value |
| --- | --- | --- | --- | --- | --- |
| Discount factor at 10% | 0.909 | 0.826 | 0.751 | 0.683 |  |
| Correct differences, discounted | 636 | 843 | 1,052 | 1,229 | ≈ 3,761 |
| Memo differences, discounted | 636 | 702 | 751 | 785 | ≈ 2,876 |

Totals are calculated before rounding.

- Correct NPV: $3{,}761 - 3{,}200 = +561$
- Memo NPV: $2{,}876 - 3{,}200 = -324$

**The decision flips from reject to accept.** The memo missed the harm that automation prevents.

#### Faded step: your turn

> [!question] Complete the repair  
> The operations manager adds that without automation, the firm would have to spend **€300k in Year 2** replacing a conveyor to keep running. With automation, the old conveyor is scrapped and this is not spent.
>
> 1. What is the Year 2 difference now?
> 2. What is the new NPV? Use the Year 2 discount factor, 0.826.

> [!check]- Answer & Why
>
> 1. Without the project, Year 2 cash is $830 - 300 = 530$. The difference is $1{,}850 - 530 = 1{,}320$.
> 2. The extra €300k is worth about $300 \times 0.826 = 248$ today, so NPV rises from 561 to about **+809**.
>
> *Why:* spending you **avoid** is cash that differs between the futures, so it counts in the project's favour. The do-nothing future is not a spend-nothing future.

#### Abstract: the invariant rule

Three terms name what you just did.

- **With-versus-without comparison:** judge a project by setting the future that includes it against the future that does not, over the same years.
- **Do-nothing baseline:** the "without" forecast. It means *not doing this project* while otherwise acting sensibly, including necessary repairs.
- **Incremental cash flow:** the cash in a given year with the project, minus the cash in that year without it.

$$
\Delta CF_t = CF_t^{\text{with}} - CF_t^{\text{without}}
$$

$$
NPV = \sum_{t=0}^{T}\frac{\Delta CF_t}{(1+r)^t}
$$

Here $\Delta$ means "difference," $t$ is the year (0 is today), $T$ is the last year counted, $r$ is the required return, and $\sum$ means "add up over all the years."

### First-Principles Mechanism & Misconceptions

#### Why "after minus before" goes wrong

Two things happen between today and Year 4: the project has its effect, and the world moves. A before-and-after comparison adds them together.

$$
\underbrace{\text{With} - \text{Today}}_{\text{before-and-after}} = \underbrace{\text{With} - \text{Without}}_{\text{caused by the project}} + \underbrace{\text{Without} - \text{Today}}_{\text{would happen anyway}}
$$

In Year 4, before the conveyor adjustment: $1{,}150 = 1{,}800 + (-650)$. The memo charged the automation system for a €650k decline it did not cause.

> [!question] Predict, then test the objection  
> A colleague says: "Last year's cash is audited fact. The do-nothing forecast is guesswork. So before-and-after is the safer method." Do you agree? Why?

> [!check]- Answer & Why  
> **Refute:** last year's figure is a fact about last year. Using it as the Year 4 baseline is still a forecast, namely "nothing will change for four years." The guess has not been removed, only hidden.
>
> **Repair:** forecast the baseline openly and record it in the assumption ledger with its evidence, such as signed pay agreements, breakdown records and customer losses. Then test how much the answer depends on it.

#### Boundary conditions

- **When before-and-after gives the right number:** only if the without-project cash equals today's cash in every year counted. That is something to show with evidence, not to assume.
- **What you can never observe:** once the system is installed, the without future does not happen. A later rise or fall in warehouse cash does not by itself show what the project did.
- **What "without" must not be:** a disaster story invented to make the project look good. It should be what management would really do.

### Contrasting Cases

#### Same project, three baselines

| Baseline claim | What it assumes | NPV (€k) | Verdict on the baseline |
| --- | --- | --- | --- |
| Frozen at today | 1,000 every year, no conveyor | −324 | Unsupported here: ignores known pressures |
| Sensible continuation | Gradual decline plus €300k conveyor | +809 | Fits the stated evidence |
| **Non-example:** total collapse | Warehouse earns zero without robots | +2,845 | Not a real choice: management would act first |

The project and its forecast are identical in all three rows. The baseline alone moves NPV by more than €3,000k, so it is a **load-bearing assumption**.

#### The error can run the other way

A different firm considers a €500k software upgrade. Cash is €1,000k today. Each year for four years it is forecast at €1,300k with the upgrade and €1,250k without, because demand is growing anyway.

| Method | Yearly gain (€k) | NPV (€k) | Decision |
| --- | --- | --- | --- |
| With minus today | 300 | +451 | Accept (wrong) |
| With minus without | 50 | −342 | Reject (right) |

| Situation | What before-and-after does |
| --- | --- |
| Baseline would **decline** | Understates the project |
| Baseline would **grow** | Overstates the project |

So you cannot fix the mistake by always adding or subtracting a safety margin. You have to forecast the baseline.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> In two sentences, explain why comparing after with before can misstate a project's value.

> [!check]- Answer & Why  
> A before-and-after change mixes what the project causes with what would have happened anyway. The decision changes only the gap between the with and without futures over the same years.

> [!question] 2. Discrimination  
> For the warehouse, which of these enter the incremental cash flow?  
> (a) The €600k rent. (b) The €3,200k system price. (c) The avoided €300k conveyor. (d) All €5,200k of Year 1 cash in with automation.

> [!check]- Answer & Why
>
> - **(a) No.** It is paid in both futures, so it cancels.
> - **(b) Yes.** It is paid only with the project, as a negative amount today.
> - **(c) Yes.** It is paid only without the project, so avoiding it helps the project.
> - **(d) Not all of it.** The without future collects €5,100k, so only €100k of cash in is incremental.

> [!question] 3. Novel transfer  
> A toll-road operator holding a concession (a time-limited right to run the road) can add a lane for €400k today. The road currently produces €400k a year. Forecasts for Years 1 to 3, before a €60k annual concession fee that is owed either way:
>
| €k | Year 1 | Year 2 | Year 3 |
| --- | --- | --- | --- |
| Extra lane | 500 | 620 | 700 |
| No extra lane (road jams) | 480 | 500 | 500 |
>
> At 10%, with discount factors 0.909, 0.826 and 0.751, should it build? Count nothing after Year 3.

> [!check]- Answer & Why  
> Incremental cash is 20, 120 and 200. The fee cancels.  
> Present value is about $18 + 99 + 150 = 268$, so NPV is $268 - 400 = -132$. **Do not build on these forecasts.**
>
> Comparing with today's €400k would give gains of 100, 220 and 300 (ignoring the fee on both sides) and an NPV of about +98. That wrongly credits the lane with traffic growth that arrives anyway. Both rows also depend on traffic demand forecasts, which should be tested.

> [!question] 4. Spiral link: what must be true?  
> Return to the memo and set the conveyor aside. Suppose the untouched warehouse earns $d$ less than €1,000k in each of Years 1 to 4. How large must $d$ be for automation to break even? The four discount factors sum to 3.170.

> [!check]- Answer & Why  
> A shortfall of $d$ each year adds $d$ to each year's incremental cash:
>
> $$
> -324 + 3.170d = 0 \quad\Rightarrow\quad d \approx 102
> $$
>
> To justify rejection, you must believe the untouched warehouse would fall short of today by **less than about €102k a year**. That is a sharper question for the board than "Is the NPV negative?"

### Retention Anchors

**Primitives**

- **With-versus-without:** two futures, same years.
- **Do-nothing baseline:** what sensibly happens if this project is not taken.
- **Incremental cash flow:** with minus without, year by year.

**Causal edges**

- Same cash in both futures → cancels.
- Spending avoided by the project → counts in its favour.
- Declining baseline ignored → project understated.
- Growing baseline ignored → project overstated.
- Baseline changes → NPV and possibly the decision change.

**Refuted misconception**

- ~~"Compare after the project with before it."~~ Compare **with** the project against **without** it.

**Diagnostic question:** "What are you assuming happens if we do not do this, and what is the evidence?"
