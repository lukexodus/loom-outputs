## Unaided capstone: a fab investment thesis

### Advance Organizer

A **fab** is a chip factory. An **investment thesis** is the argument that money spent now will return more later. You have already tested the pieces of such an argument one at a time. Here you connect them and reach a decision on your own.

| Earlier capstone | What you practised | Its place in a thesis |
| --- | --- | --- |
| Stress-test a yield claim (ch01.it06) | What share of chips will work? | Supply of good chips |
| Audit a next-node claim (ch02.it06) | Faster or cheaper than what, under what conditions? | The headline promise |
| Judge a lithography roadmap (ch03.it06) | Can the patterns be printed at the needed rate? | Wafers per month |
| Choose a package (ch04.it06) | Can the chips be assembled into the product? | Shippable units |

You will also use one habit from ch08.it04: find the assumption that flips the answer.

**The problem solved:** every claim in a pitch can sound reasonable while the pitch as a whole still loses money.

> [!question] Entry Prediction  
> A company called Northgate says its new fab can supply enough chips for 6.48 million good products a year. Its packaging supplier can support only 4.5 million. Northgate forecasts that customers will want 6 million, and it holds signed orders for 2 million.
>
> Commit before reading on: which of these four numbers can you count on selling each year? What would have to be true to sell more?

> [!check]- Answer & Why  
> Count on **2 million**, because only those have signatures. You could reach 4.5 million if the forecast orders arrive. Reaching 6 million also needs more packaging supply. Reaching 6.48 million needs more packaging *and* more orders than even the forecast shows.
>
> Sales cannot exceed what you can make, what you can package, or what someone will buy. The smallest of these sets the number.

### Concrete-to-Abstract Model

#### Four breakdowns (invented teaching cases)

**1. The big chip that mostly fails.** A **die** is one chip's rectangle on a silicon disc called a **wafer**. A **killer defect** is a flaw that ruins a die. With $D = 0.5$ killer defects per cm², the share of working dies is $Y = e^{-AD}$, where $A$ is die area.

- A 1 cm² die: $e^{-0.5} \approx 61\%$ work.
- A 4 cm² die: $e^{-2} \approx 14\%$ work.

**2. The chiplet rescue, and its bill.** Split the 4 cm² chip into four 1 cm² **chiplets** (small dies that act together). Test each one, then mount the good ones on an **interposer**, a silicon base plate that wires them together. Suppose each mounting succeeds 98% of the time, so all four succeed $0.98^4 \approx 92\%$ of the time.

| Design | Wafer area used per working product (ignoring edge loss) |
| --- | --- |
| One big die | $4 / 0.135 \approx 29.6$ cm² |
| Four chiplets | $4 / 0.607 / 0.922 \approx 7.2$ cm² |

The chiplets save silicon. The bill is extra testing, an interposer, energy to move data between dies, and dependence on a packaging supplier.

**3. The controller that chased noise.** A coating step is on target, but readings scatter randomly by 2 nm (a nanometer, nm, is a billionth of a meter) from wafer to wafer. A controller "corrects" the full error after every wafer. It is reacting to chance, so it adds yesterday's random error to today's. If each wafer's scatter is independent, the spread grows from 2 nm to about $\sqrt{2} \times 2 \approx 2.8$ nm. This is tampering.

**4. The robot line that was walked back.** Five robot stations in a row are each running 95% of the time. With no parts stored between them, and independent failures, any stop halts the line: $0.95^5 \approx 77\%$ uptime.

| Line | Speed while running | Uptime | Average output |
| --- | --- | --- | --- |
| All robot | 100 per hour | 77% | 77 per hour |
| People plus machines | 90 per hour | 92% | 83 per hour |

The factory removed some robots and brought people back to clear faults.

#### Connecting them: the thesis dependency chain

Each breakdown damages a different link. A **thesis dependency chain** is the ordered set of things that must be true for the money to come back, where each link feeds the next.

```mermaid
flowchart TD
  C["Roadmap claim: what improves, versus what?"] --> L["Lithography: wafers printed per month"]
  L --> Y["Yield: good dies per wafer"]
  K["Sensing and control"] --> Y
  L -. "more light dose: fewer random defects, slower printing" .-> Y
  Y --> P["Packaging: good products, capped by supplier"]
  A["Automation and people: uptime and running cost"] --> L
  A --> P
  P --> S["Units sold: smaller of supply and demand"]
  D["Demand: orders"] --> S
  S --> V["Value: discounted cash minus investment"]
```

**Lithography** means printing the chip's patterns onto wafers with light. The invariant (the rule that holds for every pitch) is:

$$
\text{units sold} = \min(\text{fab supply},\ \text{packaging supply},\ \text{demand})
$$

Improving a link that is not the smallest adds no sales.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the Northgate thesis

> "Our '2 nm' fab is leading edge, so it is a safe bet. We will start 5,000 wafers a month at 80% yield, predicted by our digital twin. Each product uses four chiplets. We need $2,000 million."

A **digital twin** is a computer model of the factory, updated with live data.

| Input | Value | Evidence behind it |
| --- | --- | --- |
| Printing machine (scanner) | 1 machine, 150 wafer passes per hour, 90% uptime | Supplier demonstration |
| Passes per wafer | 15 | Design plan |
| Dies that fit on a wafer | 600, each 1 cm² | Geometry |
| Die yield | 80% | Model only, no wafers yet |
| Assembly yield per product | 90% | Trial production |
| Packaging supplier limit | 5.0 million assembly attempts a year | Written contract |
| Demand | 6.0 million forecast, 2.0 million signed | Sales team and contracts |
| Price per good product | $300 | Assumed to hold |
| Cost per assembly attempt | $50 | Trial production |
| Yearly running cost, wafers included | $500 million | Estimate |

Simplifying assumptions: $2,000 million is paid now, followed by six full years of sales, a 10\% discount rate, no tax and no resale value. Running cost stays at $500 million even if output falls.

**Step 1. Unpack the headline.** "2 nm" is a product label, not a measured size that guarantees speed or cost. "Safe" names no baseline and no conditions.  
*Why first:* a label cannot enter a calculation. Only quantities can.

**Step 2. Lithography.** A month has about 720 hours.

$$
\frac{150 \times 0.90 \times 720}{15} = 6{,}480 \text{ wafers per month}
$$

This covers the planned 5,000.  
*Why:* a yield promise is worth nothing for wafers that cannot be printed.

**Step 3. Yield.** $60{,}000 \text{ wafers a year} \times 600 \times 0.80 = 28.8$ million good dies, enough for **7.2 million** assembly attempts.  
*Why:* dividing by four chiplets turns dies into the thing customers buy.

**Step 4. Packaging.** The supplier allows only 5.0 million attempts. At 90% success, that gives **4.5 million** good products.  
*Why:* supply is capped by the scarcest input.

**Step 5. Demand.** The smaller of 4.5 million supply and 6.0 million forecast is 4.5 million. Signed orders cover only 2.0 million of it.

**Step 6. Value.** In $ millions, with units in millions:

$$
\text{yearly cash} = (4.5 \times 300) - (5.0 \times 50) - 500 = 600
$$

Six yearly payments discounted at 10% are worth 4.355 times one payment today. So **net present value (NPV)**, today's worth of the future cash minus the investment, is:

$$
600 \times 4.355 - 2000 \approx +613
$$

*Why not stop here:* this is only the value *if the claims are true*.

**Step 7. Find the flip point.** Each good product brings in $300 - 50/0.9 \approx 244.4$ dollars after assembly cost. NPV is zero when yearly cash is $2000/4.355 \approx 459$:

$$
244.4\,q - 500 = 459 \quad\Rightarrow\quad q \approx 3.92 \text{ million good products a year}
$$

Now change linked inputs together.

| Scenario | Units sold (millions) | NPV ($ millions) | What limits sales |
| --- | --- | --- | --- |
| As claimed | 4.50 | +613 | Packaging |
| Yield 50% instead of 80% | 4.05 | +134 | Yield |
| Yield 50%, plus scanner at 100 per hour and 80% uptime | 3.11 | −866 | Printing and yield |
| Demand only 3.0 million | 3.00 | −984 | Demand |
| Signed orders only | 2.00 | −2,048 | Demand |

The third row is linked for a reason. Extra light dose fights random printing defects but slows the scanner. Here it slows printing to 3,840 wafers a month while other defects still hold yield at 50%.

One more risk: if sales start a year late, NPV falls to about +68, even if you generously assume no running cost in the lost year.

**Step 8. Write the evidence request list.** An **evidence request list** names, for each weak link, the proof you need and the result that would change your decision. Evidence climbs a ladder: lab demo, then trial production, then volume production.

| Link | Ask for | Result that changes the decision |
| --- | --- | --- |
| Demand | Binding orders, and what happens if a customer cancels | Below 3.92 million a year |
| Printing and yield | Trial wafers at the production light dose: defect count and passes per hour, measured together | Together they support fewer than 3.92 million |
| Packaging | Supplier's delivery record and allocation terms | Below 4.36 million attempts ($3.92/0.9$) |
| Schedule | Dated ramp plan with yield milestones | Sales slip of a year or more |
| Control | Product spread with the controller on and off | Spread is no smaller with it on |
| Digital twin | Predictions checked against wafers it was not tuned on | Misses large enough to move yield past the flip point |

**Step 9. Rule.** An **invest, stage or decline verdict** is a decision with its conditions written down.

```mermaid
flowchart TD
  Q1{"Value positive using claims, corrected by any evidence?"} -- No --> X["DECLINE"]
  Q1 -- Yes --> Q2{"Still positive in the plausible weak cases?"}
  Q2 -- Yes --> I["INVEST, with stated conditions"]
  Q2 -- No --> Q3{"Can a smaller first payment test the weak links?"}
  Q3 -- Yes --> S["STAGE, with numbered gates"]
  Q3 -- No --> X
```

**Verdict: stage.** Release a first $300 million of the $2,000 million for a trial line. Release the rest only if all three gates pass:

1. Signed orders reach at least 4.0 million a year.
2. Measured yield and printing rate together support at least 4.0 million good products a year.
3. Packaging supply of at least 4.5 million attempts is confirmed.

The gates sit slightly above the flip point to leave some margin. A trial line cannot prove volume-production uptime, so passing lowers the risk without removing it. Staging also costs time, so plan the trial to overlap with work that must happen anyway.

#### Faded practice

> [!question] Your turn: is more packaging worth buying?  
> For an extra $300 million paid now, Northgate can raise packaging supply to 7.0 million attempts a year. Keep the forecast demand of 6.0 million.
>
> 1. *(Given)* At 80% yield, the fab supports 7.2 million attempts.
> 2. Find the units sold.
> 3. Find the NPV of the **extra** spending.
> 4. Repeat at 50% yield, with the scanner still at its claimed rate.
> 5. Rule: invest in the extra supply, stage it, or decline it?

> [!check]- Answer & Why  
> **At 80% yield:** $\min(7.2, 7.0) \times 0.9 = 6.3$ million good products, but demand is 6.0 million, so sales are 6.0 million. Demand now binds. Attempts needed are $6.0/0.9 \approx 6.67$ million.
>
> Yearly cash is $6.0 \times 300 - 6.67 \times 50 - 500 \approx 967$, a gain of 367. The extra NPV is $367 \times 4.355 - 300 \approx +1{,}297$.
>
> **At 50% yield:** the fab supports only 4.5 million attempts, below the existing 5.0 million limit. The new supply adds nothing, so the extra NPV is **−300**.
>
> **Verdict: stage.** Secure an option if the supplier offers an affordable one. Pay in full only once yield is well above about 56% (the point where the fab outgrows 5.0 million attempts) and orders exceed 4.5 million.
>
> **Why:** removing a limit pays only while that limit is the one binding.

#### Misconception repair

**"A leading-edge label makes a fab a safe bet."** Northgate keeps its "2 nm" label in every row of the scenario table, while NPV runs from +613 to −2,048. The label did not move; the links did.

**"A smaller nanometer number means proportionally faster and cheaper chips."** Reading "3 nm to 2 nm" as a true shrink would predict a chip $(2/3)^2 \approx 44\%$ of its old area. Suppose instead that logic packs 1.2 times denser, on-chip memory does not shrink, the chip's area was half each, and a wafer costs 1.3 times more:

$$
\text{new area} = \frac{0.5}{1.2} + \frac{0.5}{1.0} \approx 0.92, \qquad \text{new cost} \approx 1.3 \times 0.92 \approx 1.19
$$

At equal yield, the chip costs about **19% more**. These are invented numbers, chosen to show the mechanism. Speed also needs its own evidence, because wire delay and power limits do not follow the label.

**"Full automation always beats keeping people in the loop."** The robot line was faster while running but shipped less. Automation can win for stable, repetitive work with rare faults. Mixed products and unusual faults favour flexible machines with trained people. Compare them task by task.

**"A digital twin will fix a weak physical model."** Live data can retune the settings a model already has. It cannot supply a cause the model leaves out, such as residue slowly building up inside a machine. The twin may match yesterday and fail under new conditions. Require checks on unseen conditions, a stated operating range, and a safe fallback outside it.

### Exit Check (Production & Transfer)

Work both without looking back.

> [!question] 1. Audit a roadmap claim  
> "Our '1.4 nm' fab prints smaller features, so its chips will be cheaper. The yield model says 85%, so investors are safe."
>
> Explain how the yield figure could be accurate and the investment could still lose money. Then name three evidence requests, each with the result that would change your decision.

> [!check]- Answer & Why  
> **Causal explanation:** yield only sets how many printed dies work. Sales can still be capped by printing rate, packaging or orders. Even with adequate sales, price minus costs may not repay the investment after discounting.
>
> **Three strong requests (others can be valid):**
>
> - Cost per good packaged product against a named current product at the same speed or power. It changes the decision if the new one is not cheaper or cannot earn a higher price.
> - Yield and wafer rate measured together at production light dose. It changes the decision if good output falls below the break-even volume.
> - Binding orders and packaging supply. It changes the decision if the smaller of the two is below break-even volume.
>
> **Why it works:** each request follows the chain to value and names a number that could overturn the claim. "Show us more data" does neither.

> [!question] 2. Rule on an unseen automation pitch  
> A chip assembly plant proposes a $120 million line with no people on the floor. Customers have a signed five-year contract for 900,000 units a year across 30 product types. Each unit brings in $50 after per-unit costs. The line runs 8,000 scheduled hours a year, with 400 product changeovers.
>
|  | No-people line | People-plus-machines line |
| --- | --- | --- |
| Investment | $120 million | $60 million |
| Yearly fixed running cost | $12 million | $20 million |
| Speed while running | 200 per hour | 150 per hour |
| Hours lost per changeover | 4 | 1 |
| Uptime outside changeovers | 6 stations in series, 97% each (vendor demo) | 92% for the whole line (volume production elsewhere) |
>
> The vendor adds that a camera "self-corrects placement after every unit," and that a digital twin tuned on 5 product types guarantees the uptime.
>
> Plausible weak cases: 92% per station for the no-people line, and 85% for the whole people-plus-machines line. Five yearly payments at 10% are worth 3.791 times one payment. Rule on both options and state your conditions.

> [!check]- Answer & Why  
> **Capacity as claimed**
>
> - No people: $(8000 - 1600) \times 200 \times 0.97^6 \approx 1.07$ million.
> - People plus machines: $(8000 - 400) \times 150 \times 0.92 \approx 1.05$ million.
>
> Both exceed the 900,000 ordered, so extra capacity earns nothing.
>
> **NPV as claimed** ($ millions)
>
> - No people: $(45 - 12) \times 3.791 - 120 \approx +5$.
> - People plus machines: $(45 - 20) \times 3.791 - 60 \approx +35$.
>
> **Weak cases**
>
> - No people: $0.92^6 \approx 0.61$, so output is about 776,000. NPV is about **−18**.
> - People plus machines: output is 969,000, still above orders. NPV stays about **+35**.
>
> **Verdict:** **decline** the no-people line as pitched and **invest** in the people-plus-machines line. A trial of the no-people design could test its weak link, but even with every claim met it is worth less than the alternative, so staging it has little point here.
>
> **Conditions:** the contract is enforceable, and the other plant's uptime applies to this product mix. The chosen line needs about 717,000 units a year to break even. Trained staff, and time for them to practise fault recovery, are part of its cost.
>
> **Claims to reject as proof:** correcting after every unit may chase camera noise, so ask for placement spread with correction on and off. A twin tuned on 5 product types is extrapolating to the other 25 and guarantees nothing about them.

### Retention Anchors

**Core primitives**

- **Thesis dependency chain:** claim → printing → yield → packaging → sales (limited by demand) → value. Control and automation act on yield, uptime and cost.
- **Evidence request list:** link, proof wanted, and the number that would change the decision.
- **Verdict:** invest, stage or decline, always with conditions.

**Causal edges**

- The smallest of fab supply, packaging supply and demand sets sales.
- More light dose can reduce random defects but slows printing.
- Correcting pure noise increases spread.
- Stations in series with no buffers multiply their uptimes.
- Removing a limit pays only while it binds.

**Boundary conditions**

- A node label is a name, not a measurement of speed, cost or safety.
- Positive NPV on claimed numbers is where testing starts.
- A model is trustworthy only within the conditions where it has been checked.
- Stage only when the first payment can actually answer the open question.
- The figures here are invented and simplified. A real decision also needs tax, ramp timing, price changes and resale value.
