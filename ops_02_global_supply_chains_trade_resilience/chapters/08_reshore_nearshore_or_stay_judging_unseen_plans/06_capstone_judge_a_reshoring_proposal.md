## Capstone: Judge a Reshoring Proposal

### Advance Organizer

This is the last unit. You will be handed a plan you have not seen and asked to **accept, reject, or restructure** it on your own.

You already have the tools:

- **Location cost:** total cost of ownership (TCO) is every cost of getting usable goods from a source, and the break-even tariff is the import tax rate at which two locations cost the same.
- **Rules of origin:** where goods are "from" for trade purposes depends on a legal test, not only on where the last step happened.
- **Reshoring** (bringing production home) moves some risks and can create new ones.
- **Sourcing audit:** trace costs, suppliers, and weak points before judging a plan.

The problem now is that a proposal can be right about one of these and wrong about the others.

#### Four incidents, four questions

| Incident | What happened | Question to ask any proposal |
| --- | --- | --- |
| **Sea route:** Suez Canal, March 2021 | The ship *Ever Given* blocked the canal for about six days. Cargo from many unrelated sellers stalled together. | Which routes do the goods *and their parts* share? |
| **Chips:** Renesas factory fire, March 2021 | A fire at one chip plant in Japan cut supply to carmakers for months. | What sits two or three supplier tiers back? |
| **Make-or-buy:** Boeing 787 | Large sections were handed to outside partners. Integration problems contributed to first delivery slipping more than three years. | Can the new arrangement actually perform during the changeover? |
| **Delivery terms** (invented case) | A buyer's container arrives water-damaged. The term was FCA (risk passes when the seller hands goods to the buyer's carrier). Finance wants the seller to pay. | Who bears each risk today, and would the move change that? |

In the last case, the damage at sea is normally the buyer's risk, pursued through its cargo insurance or against the carrier, whose liability is limited. A claim against the seller would need a separate fault, such as inadequate packing.

> [!question] Entry Prediction  
> Tidewell Marine buys 100,000 pump controllers a year from an assembler in Country A. Its board receives this proposal:
>
> *"A home assembly line can supply each controller for $48. Today we pay $40, plus $10 duty, plus $3 freight, or $53. Move everything home, save $500,000 a year, and end our supply risk."*
>
> Each controller uses a circuit board from Country A carrying a chip from a single factory. Before reading on, predict: (1) will the saving grow, shrink, or reverse once all costs are counted, and (2) which risk will survive the move?

> [!check]- Answer & Why  
> The saving reverses. The home line still imports boards and pays duty on them, and moving has one-time costs. The single chip factory survives the move, because changing who assembles the controller does not change who makes the chip inside it.

### Concrete-to-Abstract Model

#### See the network before judging the move

```mermaid
flowchart LR
    F["Chip factory F<br/>only source"] --> B["Board maker<br/>Country A"]
    B -->|"today"| AS["Assembler<br/>Country A"]
    AS -->|"finished goods by sea<br/>through a chokepoint"| T["Tidewell warehouse<br/>home"]
    B -.->|"proposal: boards by sea<br/>through same chokepoint"| H["New assembly line<br/>home"]
    H -.-> T
    T --> C["Customers"]
```

Solid arrows show today's path and dashed arrows show the proposed one. The chip factory and board maker appear in both.

**Invariant:** moving one step of a supply chain changes only the costs and risks tied to that step and the links touching it. Upstream dependencies come along unless the plan changes them too.

#### The ledger of risks

A **ledger of risks removed, retained, and added** is a three-way sorting of what a proposal does:

- **Removed:** the exposure no longer exists after the change.
- **Retained:** it still exists, even if it is smaller or now sits in a different place.
- **Added:** the change itself creates it.

It works because "less risk" is a net claim. You cannot check it by listing only what goes away.

#### More than two choices

A **phased relocation** moves in stages, with a test that must be passed before the next stage. A **partial relocation** moves only some volume or some production steps, and may stop there. A plan can be both. Staying and strengthening the current chain is also an option.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Tidewell

All figures are invented for teaching, including the tariff. Carrying cost is 25% a year, applied to the purchase price only to keep the arithmetic simple. Lost margin from a stoppage is $10,000 a day.

**Step 1: Test the cost claim.** Compare the same cost lines on both sides.

| Per controller | Stay | Full reshore |
| --- | --- | --- |
| Purchase price | $40.00 | $48.00 |
| Import duty at 25% | $10.00 (on $40) | $6.00 (on a $24 board) |
| Freight and insurance | $3.00 | $1.00 |
| Carrying cost | $2.00 (73 days) | $1.20 (36.5 days) |
| Cost of poor quality | $1.50 | $1.00 |
| One-time move cost | none | $2.60 |
| **TCO** | **$56.50** | **$59.80** |

The one-time cost is $900,000 for tooling, training, and qualification plus $400,000 of first-year ramp-up losses. Spread over five years, or 500,000 units, that is $2.60 each.

Reshoring costs $3.30 more per unit, or **$330,000 a year**, instead of saving $500,000.

*Why solve for the tariff?* The board may expect the rate to change. Let $t$ be the tariff rate:

$$
\underbrace{46.50+40t}_{\text{Stay}}=\underbrace{53.80+24t}_{\text{Reshore}}\quad\Rightarrow\quad t\approx 45.6\%
$$

The tariff raises the home option's cost too, through the imported board. Leave out that $6 line and you would get a break-even of about 18%, wrongly concluding that 25% already justifies the move.

**Step 2: Test the origin assumption.** The full proposal adds: *"Home assembly also gets us duty-free entry to partner market P."* Suppose P's agreement requires 60% **regional value content**, meaning the share of the product's value that comes from inside the qualifying region. Under this agreement's simplified formula:

$$
\frac{48-24}{48}=50\%
$$

This fails. Strike the benefit. *Why:* "assembled at home" describes an activity, while origin is decided by the rule in the relevant agreement. Other agreements may use other tests, such as whether the product was substantially transformed.

**Step 3: Test the upstream map.** Tidewell has 30 days of cover against a chip stoppage (**time-to-survive**). Restoring supply takes 120 days (**time-to-recover**). The exposure gap is 90 days.

$$
90\times\$10{,}000=\$900{,}000 \text{ per event}
$$

At one event in 20 years, expected loss is $45,000 a year. It is the same before and after reshoring. *Why use both figures:* $45,000 helps compare spending, while $900,000 shows what the firm must be able to survive when the event occurs.

**Step 4: Test the ramp-up exposure.** Suppose the new line starts 60 days late and Tidewell holds 30 days of finished controllers.

- The 30-day gap would lose $300,000.
- An **air bridge** (temporarily flying goods in) from the old assembler needs about 274 units a day for 30 days. At $6 extra per unit, that costs about $49,000.

Flying is far cheaper than stopping, **but only if the old assembler can still build and air space is available**. *Why this matters:* ending the old contract on day one destroys the fallback just when the new line is least proven.

#### Step 5: Write the ledger

| Exposure | Effect of full reshoring | Entry |
| --- | --- | --- |
| Duty on imported finished controllers | Gone | **Removed** |
| Sea delay or damage to finished controllers | No ocean leg | **Removed** |
| Duty and sea delay on boards | Smaller value, same route | **Retained** |
| Single chip factory | Unchanged | **Retained** |
| Single assembly site can fail | Moves from A to home | **Retained** |
| Low yield, missing skills, immature local suppliers | New during ramp-up | **Added** |
| New line beside the warehouse (assumed) | One flood could hit both | **Added** |

#### Step 6: Restructure

The first action targets the retained chip risk. Tidewell buys 90 more days of chips, owns them, and releases them to the board maker when needed. This assumes the chips store well and the board maker keeps operating.

- Stock: $274\times90=24{,}660$ chips at $4 each, or $98,640.
- Annual resilience premium at 25%: $24,660.
- Expected loss avoided: $45,000 a year.

The buffer raises time-to-survive to 120 days and closes the modeled gap. It breaks even if the stoppage occurs about once in 36 years or more often.

```mermaid
flowchart TD
    S0["Now: stay with assembler A<br/>add 90 days of chips"] --> Q{"Tariff near 46%<br/>and expected to last?"}
    Q -->|"No"| R["Hold and review<br/>every six months"]
    R --> Q
    Q -->|"Yes"| P["Pilot: 30% of volume at home<br/>keep A for 70%"]
    P --> G{"Quality, cost and on-time<br/>targets met for 6 months?"}
    G -->|"Yes"| E["Recalculate, then decide<br/>on further transfer"]
    G -->|"No"| K["Pause: fix or withdraw<br/>A remains the fallback"]
```

**A pilot is not free.** Assume its one-time cost is $600,000 over five years, the home per-unit costs still apply, and A keeps its price at lower volume. The last two are uncertain and must be checked.

| At a 25% tariff | Extra cost per year versus Stay |
| --- | --- |
| Full reshore | $330,000 |
| 30% pilot | $141,000 |

The pilot commits less money but has a higher break-even tariff (about 54%), because its fixed cost is spread over fewer units. Starting it near 46% means paying roughly $40,000 a year to learn before committing fully. That is why it waits for a trigger. Once spent, pilot money is sunk and should not by itself justify expansion.

**Verdict: restructure.** Do not approve the full move. Fund the chip buffer and adopt the staged plan. Revisit if the tariff, chip supply, or assembler A's price or capacity changes materially.

#### Your turn: the two-supplier counterproposal

A director says: *"Keep assembly in A, but split board purchases 60/40 between two board makers. Then we cannot be cut off."* Both boards use the chip from factory F. With this plan, time-to-survive for a chip stoppage is 40 days.

The **Herfindahl-Hirschman Index (HHI)** adds the squares of supply shares. Its reciprocal, $1/\text{HHI}$, is the effective number of sources.

> [!question] Complete the steps
>
> 1. Board tier (done for you): $0.6^2+0.4^2=0.52$, or about 1.9 effective sources.
> 2. Calculate the HHI and effective sources at the chip tier.
> 3. With 120 days to recover, $10,000 lost per day, and one event in 20 years, find the gap, event loss, and annual expected loss.
> 4. Enter the second board maker in the ledger: what does it help with, and what does it leave?

> [!check]- Answer & Why  
> 2. HHI is $1^2=1$, so there is **one** effective chip source.  
> 3. The gap is $120-40=80$ days, the event loss is $800,000, and expected loss is $40,000 a year.  
> 4. It can reduce exposure to a failure at one board maker, if the other has enough capacity. The chip stoppage is **retained**. The improvement from $45,000 to $40,000 comes from the extra 10 days of cover, not from having two board makers. The two suppliers form a diamond: separate at tier 1, joined further upstream.

#### Repair the tempting shortcuts

**"The lowest unit price gives the lowest TCO."** A third assembler quotes $37. Add $9.25 duty, $3 freight, $3.70 carrying cost for longer waits, and $4.50 quality cost. TCO is $57.45. It is $3 cheaper on price and $0.95 dearer in total than staying.

**"Once the cost gap closes, the proposal is sound."** At a 50% tariff, full reshoring is cheaper in our model. It still has the same chip gap and still faces ramp-up failure. Cost is one test, not approval.

**"Reshoring automatically lowers risk."** Read the ledger. Reshoring removes some exposures, retains others, and adds new ones. The net result must be shown.

**"A second supplier removes the chokepoint."** It does not when both depend on the same upstream source. Their failures then have a common cause.

**"We must either reshore everything or change nothing."** Tidewell's better answer changes its buffer now and reserves a partial, phased move for stated conditions.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Why can final assembly move home while the chip exposure stays the same? Name two changes that could reduce that exposure.

> [!check]- Answer & Why  
> The move replaces the assembler, but the controller still needs the same chip from factory F. Both time-to-recover and chip cover can remain unchanged. You could hold more chips (longer survival), qualify a truly independent second chip source (faster or partial recovery), or redesign the board to accept substitutes. Check that any "second source" does not depend on F further upstream.

> [!question] 2. Judge an unseen proposal  
> An e-bike company proposes moving all motor assembly to nearby Country N.
>
> - Current TCO is $212 per motor.
> - The proposal shows $205 in N, excluding one-time cost and assuming duty-free entry.
> - Duty-free entry requires 60% regional value content. Motor value is $150, including $75 of non-regional materials. Use (value minus non-regional materials) divided by value.
> - If it fails, duty is 10% of $150.
> - The move costs $1.2 million once. Volume is 40,000 a year, and the evaluation period is three years.
> - Current and proposed suppliers use magnets from the same single processor.
>
> Give a verdict and state what could change it.

> [!check]- Answer & Why  
> **Cost:** the one-time cost is $\$1{,}200{,}000/120{,}000=\$10$ per motor.
>
> **Origin:** $(150-75)/150=50\%$, which fails the 60% rule. Duty adds $15.
>
> **Total:** $205+15+10=\$230$, or $18 more than staying.
>
> **Ledger:** the magnet chokepoint is retained and ramp-up risk is added. Removed risks need evidence about routes and policies, which the proposal does not give.
>
> **Verdict:** reject it as written and request a restructured plan. To qualify, non-regional materials must be no more than $60. Even then TCO is $215 over three years, assuming the replacement materials cost no more. Over five years it would be $211, only $1 below staying. That result is too thin to trust without testing price, demand, and ramp-up assumptions. Consider strengthening the current chain against the magnet risk, followed by a partial pilot only if its separate costs justify it.

> [!question] 3. Handle a freight disruption  
> Tidewell is still buying from A. A route closure delays needed controllers by 25 days, but only 10 days of cover remain. It can fly units for $6 extra each and uses 274 a day. Should it reshore, wait, or expedite?

> [!check]- Answer & Why  
> **Expedite only the gap.** The shortage is 15 days, so waiting loses $150,000. Flying $15\times274=4{,}110$ units costs $24,660 extra. Leave the rest by sea. This assumes units and air space are available and the flight arrives before the 10 days run out. One delay calls for a response and a review of buffers and routes. By itself it does not establish a case for reshoring.

### Retention Anchors

**Four tests, then the ledger**

1. **Cost:** same TCO lines on each side, including imported parts and one-time costs.
2. **Origin:** apply the actual rule for the product and market.
3. **Upstream:** find shared sources and routes, then compare time-to-survive with time-to-recover.
4. **Ramp-up:** ask what happens if the new source is late or poor, and whether a fallback remains.
5. **Ledger:** sort exposures into removed, retained, and added.

**Causal links**

- Imported parts carry duty into the home option → the break-even tariff can rise.
- Suppliers share an upstream source → they can fail together.
- Old capacity is closed before the new line is proven → fallback disappears.
- A smaller first stage carries its own fixed costs → less money committed, but possibly a higher cost per unit.

**Boundaries**

- A break-even result holds only while its other assumptions hold.
- Expected loss does not show whether the firm can survive one severe event.
- Phasing helps only if it has measurable gates and a fallback that really exists.
- Label facts as **known, assumed, or unknown**, and state what would flip your recommendation.

**Your final move on any proposal:** "I accept, reject, or restructure it because ___. These risks remain: ___. I would change my decision if ___."
