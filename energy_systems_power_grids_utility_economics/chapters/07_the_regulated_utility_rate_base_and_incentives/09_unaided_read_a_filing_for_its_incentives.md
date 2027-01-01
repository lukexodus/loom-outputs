## Unaided: Read a Filing for Its Incentives

### Advance Organizer

**Where you are.** You can list what enters rate base, build a revenue requirement, and explain capital bias. In *Changing What Gets Rewarded*, you saw that regulators can change which choice earns a utility money. Now you read a filing you have never seen, with no one pointing at the weak spot.

**The problem this solves.** A filing is a utility's formal request to its regulator (the **commission**). It explains why spending is good. It may not say how the spending also pays the utility.

| Term | Plain meaning |
| --- | --- |
| **Rate base** | Money invested in utility equipment and not yet paid back through depreciation |
| **Depreciation** | The yearly slice of an asset's cost that customers pay back |
| **Return** | The yearly earnings allowed on rate base, covering lenders and shareholders |
| **Operating expense** | Yearly running cost, recovered without an added return in this unit's cases |
| **Revenue requirement** | Total money the utility may collect in a year |
| **Prudence** | Whether the decision was reasonable given what was knowable when it was made |

> [!question] Entry Prediction  
> A utility can fix a future overload in two ways: build equipment for $60 million, or pay another company $3 million a year for a battery service. The utility also had a blackout last summer and cites it as the reason to build.
>
> 1. Which option is the utility likely to prefer, and why?
> 2. Does the blackout show that building is needed?

> [!check]- Answer & Why
>
> 1. **Likely the build**, if its allowed return is higher than what the money really costs it. The $60 million enters rate base and earns. The service fee is only passed through.
> 2. **Not by itself.** A blackout shows that something failed. It does not show that *this* equipment would have prevented it. You need the chain of events.

---

### Concrete-to-Abstract Model

#### The case

*Harbor Point Electric is invented, and its numbers are simplified. Taxes are left out.*

> **Filing excerpt:** "Following last August's blackout, and to secure reliability as demand grows, we request approval for a third transformer at Bayside Substation ($60 million)."

A **substation** is a fenced yard where **transformers** lower voltage for local delivery. Bayside has two. Planners require that if one fails, the other can carry the whole load (the N−1 rule). That makes the safe limit **60 MW**.

The blackout post-mortem reads:

| Time | Event |
| --- | --- |
| 18:40 | A tree touches a neighboring power line (load at Bayside: 58 MW) |
| 18:40 | That line's protection disconnects it, as designed |
| 18:41 | A **relay** (automatic disconnect switch control) with a wrong setting also disconnects Bayside's healthy supply line |
| 18:41 | Bayside loses its supply, and 20,000 customers go dark |

<!-- tapestry-visual:start id=ch07.it09.v1 -->
![A tree touches a neighboring line, the substation's supply line is wrongly disconnected, and the substation with its existing and proposed transformers, plus the homes beyond it, lose power.](Attachments/ch07_it09_v1.jpg)
*The failure is upstream. The proposed equipment sits downstream of it.*
<!-- tapestry-visual:end id=ch07.it09.v1 -->

The filing also has a second, separate argument: growth. Its forecast for a hot evening three years from now is below.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 540 260" role="img" style="width:100%;max-width:540px;font-family:sans-serif;font-size:12px;fill:currentColor">  
<title>Forecast hot-evening load against the 60 MW safe limit (svg_diagram)</title>  
<text x="10" y="16">Forecast load, MW (axis starts at 40) (svg_diagram)</text>  
<g fill="currentColor" fill-opacity="0.2">  
<rect x="50" y="102" width="40" height="108" /><rect x="110" y="90" width="40" height="120" /><rect x="170" y="90" width="40" height="120" /><rect x="230" y="90" width="40" height="120" /><rect x="290" y="90" width="40" height="120" /><rect x="350" y="96" width="40" height="114" />  
</g>  
<g fill="`#d9534f`">  
<rect x="110" y="78" width="40" height="12" /><rect x="170" y="60" width="40" height="30" /><rect x="230" y="54" width="40" height="36" /><rect x="290" y="72" width="40" height="18" />  
</g>  
<line x1="40" y1="90" x2="400" y2="90" stroke="currentColor" stroke-width="2" />  
<line x1="40" y1="102" x2="400" y2="102" stroke="currentColor" stroke-dasharray="5 4" />  
<line x1="40" y1="210" x2="400" y2="210" stroke="currentColor" />  
<text x="408" y="89">Safe limit: 60</text>  
<text x="408" y="109">Blackout night: 58</text>  
<g text-anchor="middle">  
<text x="130" y="72">+2</text><text x="190" y="54">+5</text><text x="250" y="48">+6</text><text x="310" y="66">+3</text>  
<text x="70" y="228">16:00</text><text x="130" y="228">17:00</text><text x="190" y="228">18:00</text><text x="250" y="228">19:00</text><text x="310" y="228">20:00</text><text x="370" y="228">21:00</text>  
<text x="220" y="250">Red = load above the limit if the forecast is right</text>  
</g>  
</svg>

The blackout happened **below** the limit. The forecast goes **above** it by at most 6 MW, for a total of $2+5+6+3 = 16$ MWh. These are two different problems.

#### The two tools

**Incentive trace** (new): follow each proposed item to the revenue line it lands in, then to what the utility earns from it, then to the evidence that would justify it.

```mermaid
flowchart TD
    A["Item in the filing"] --> B{"Where is it booked?"}
    B -->|"Capital"| C["Enters rate base"]
    B -->|"Operating or pass-through"| D["Recovered at cost"]
    C --> E["Return added each year"]
    D --> F["No added return"]
    E --> G["Compare: which choice pays the utility more?"]
    F --> G
    G --> H["Test the need with evidence"]
    H --> I["Cause"]
    H --> J["Need"]
    H --> K["Alternatives"]
    H --> L["Timing"]
```

**Rate-base growth check** (new): find how fast rate base grows with and without the proposal, then compare that with growth in whatever the spending is meant to serve.

$$
\text{Rate-base growth} = \frac{\text{additions} - \text{depreciation} - \text{retirements}}{\text{starting rate base}}
$$

Here, **retirements** means the unrecovered value of equipment removed from service.

**The invariant:** a stated purpose tells you what the utility *says* the money does. The booking tells you what the utility *earns*. Only evidence tells you whether customers *need* it.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: Harbor Point

**Given:** starting rate base $400 million; depreciation $20 million a year; routine additions $24 million; no retirements. Operating expense is $45 million and purchased power (passed through at cost) is $105 million. Money is half borrowed at 5% and half from shareholders at 10%.

**Step 1: Find the blended cost of money.**

$$
0.5 \times 5\% + 0.5 \times 10\% = 7.5\%
$$

*Why:* every dollar of rate base earns this blended rate (the weighted average cost of capital).

**Step 2: Rebuild the revenue requirement.** The transformer lasts 40 years, so depreciation is $60/40 = 1.5$ million. It adds $0.5 million of yearly upkeep. The test year (the sample year used to set rates) counts the new asset at its full $60 million.

| Line ($ million) | Without project | With project |
| --- | --- | --- |
| Rate base | 404 | 464 |
| Return at 7.5% | 30.3 | 34.8 |
| Depreciation | 20.0 | 21.5 |
| Operating expense | 45.0 | 45.5 |
| Purchased power | 105.0 | 105.0 |
| **Revenue requirement** | **200.3** | **206.8** |

*Why:* the two columns isolate what the proposal changes: **$6.5 million more per year, about 3.2%.**

**Step 3: Run the rate-base growth check.** Without the project, growth is $4/400 = 1\%$. With it, growth is $64/400 = 16\%$. Peak demand on the whole system grows about 1% a year.

*Why:* the gap is a **flag**, not proof of waste. Lumpy equipment and replacing worn assets can justify a jump. It tells you where to look.

**Step 4: Trace the incentive.** A firm offers a battery service: 8 MW and 24 MWh for $3 million a year, charging energy included.

To compare fairly, turn the $60 million into a level yearly payment over 40 years. At 7.5%, the factor is 0.0794:

$$
60 \times 0.0794 + 0.5 \approx 5.3 \text{ million per year}
$$

|  | Build transformer | Buy battery service |
| --- | --- | --- |
| Customers pay (level, yearly) | about $5.3 million | $3.0 million |
| Added to rate base | $60 million | $0 |
| Shareholder return, first year | $30 \times 10\% =$ $3.0 million | $0 |

*Why:* the choice that costs customers more is the one that pays shareholders. If shareholders' money really costs 8% and the allowed return is 10%, the surplus on $30 million of their money is about $0.6 million in the first year. That surplus is the source of the pull toward building.

**Step 5: State what evidence would show need.**

| Question | Evidence to require | Current reading |
| --- | --- | --- |
| **Cause:** would it have stopped the blackout? | Post-mortem chain | **No.** Supply was cut upstream. Fix the relay setting. |
| **Need:** will load exceed 60 MW? | Forecast, its past accuracy, transformer condition data | Possible; not yet shown |
| **Alternatives:** can something else cover it? | Battery can give at least 6 MW and 16 MWh, can recharge overnight, and stays contracted | Ratings are enough on paper (8 MW, 24 MWh) |
| **Timing:** when is it needed? | First year the limit is exceeded, and build time | About year three in the forecast |

**Reading:** the blackout does not support this purchase. Growth *might*. The level-cost comparison assumes the $3 million price and the same performance hold for 40 years, so the commission should test that too.

#### Faded practice: you finish it

> [!question] Faded Step: Burying the lines  
> Another utility has rate base of $800 million. Routine additions equal depreciation, and there are no retirements. It proposes moving overhead lines underground "for reliability":
>
> - Cost $100 million, life 50 years, saves $1 million a year in upkeep
> - Level payment factor at 7.5% over 50 years: 0.0771
> - Money is half shareholder, at 10%
> - These lines now average 20,000 customer-hours of outage a year (one customer without power for one hour is one customer-hour)
> - The filing says burying avoids 16,000 of them
> - An engineering study says extra tree trimming, at $4 million a year, avoids 12,000
>
> **Already done:** rate-base growth is $100/800 = 12.5\%$ with the project and 0% without.
>
> **You finish:** (a) the level yearly cost of burying, (b) the shareholder return under each option in year one, (c) the cost per avoided customer-hour, and (d) one piece of evidence you would require.

> [!check]- Answer & Why  
> **(a)** $100 \times 0.0771 - 1 = 6.71$ million a year. The upkeep saving counts in the project's favor.
>
> **(b)** Burying: $100 \times 0.5 \times 10\% = 5$ million. Trimming: zero, because it is operating expense.
>
> **(c)** Burying: $6.71\text{ million}/16{,}000 \approx \$419$. Trimming: $4\text{ million}/12{,}000 \approx \$333$. The *extra* 4,000 hours from burying cost $2.71\text{ million}/4{,}000 \approx \$678$ each.
>
> **(d)** Outage records by cause for these exact lines, or a check of the 16,000 figure against lines already buried. *Why:* if most outages come from failures that start elsewhere, burying these lines will not avoid them.
>
> The arithmetic does not decide whether the extra hours are worth $678 each. It shows the commission exactly what it would be buying.

#### Misconception repair

**"The filing says it is for reliability, so the spending is prudent."**

This is false. "Reliability" is a claim that needs support. At Harbor Point, the blackout was real and the stated goal was sincere, yet the equipment would not have interrupted the chain of events. A prudence review asks what the utility knew or should have known, and what else it could have done. A commission may refuse to put unsupported cost into rates (a **disallowance**). Consumer advocates and other parties to the case can press for the missing support.

The reverse error is also false: earning a return does **not** prove the spending is unnecessary.

Three related traps often appear inside filings:

| Tempting claim | Repair |
| --- | --- |
| "Rate-of-return regulation rewards using capital efficiently." | It adds return as approved investment grows. Solving the problem with a cheaper service adds no rate base. |
| "Lowest levelized cost means cheapest for the system." | Levelized cost (lifetime cost per MWh) leaves out much of *when* and *where* power arrives, backup, network, and balancing costs. |
| "A battery stores electricity like a fuel tank." | It converts energy, loses some on the round trip, and is limited in both MW and MWh. |

---

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> In three sentences or fewer, explain how a utility can sincerely care about reliability and still propose more capital than customers need.

> [!check]- Answer & Why  
> A sample answer: "Capital spending enters rate base and earns a return, while many alternatives are recovered only at cost. If the allowed return exceeds the real cost of money, building pays the utility more. A sincere reliability goal can be met in several ways, and that difference in pay can tilt which one gets proposed."
>
> *Why it matters:* you do not need to assume bad faith. The pull comes from the payment rule.

> [!question] Part 2: An unseen filing  
> Sunridge Utility has rate base of $500 million. Routine additions equal depreciation, and there are no retirements. It asks to own a battery:
>
> *"For reliability, a $90 million, 50 MW, 200 MWh battery will store wasted solar like a fuel tank and deliver 200 MWh every evening at the lowest levelized cost."*
>
> A typical spring day looks like this. Other plants cannot run below 100 MW, so extra solar is **curtailed** (deliberately not used). **Net load** is demand minus solar.
>
| Hour | Demand (MW) | Solar available (MW) | Net load (MW) | Curtailed (MW) |
| --- | --- | --- | --- | --- |
| 11:00 | 260 | 200 | 60 | 40 |
| 12:00 | 260 | 220 | 40 | 60 |
| 13:00 | 265 | 215 | 50 | 50 |
| 14:00 | 270 | 200 | 70 | 30 |
| 19:00 | 360 | 0 | 360 | 0 |
>
> Other facts: 85% round-trip efficiency; 15-year life; level payment factor 0.1133; upkeep $1 million a year; half the money is from shareholders at 10\%, and the blended rate is 7.5\%. Another firm offers the same service on a 15-year contract for $8 million a year. Assume no other hours have curtailment.
>
> **Without looking back:**
>
> 1. Run the rate-base growth check.
> 2. Find the first-year addition to the revenue requirement.
> 3. Trace the incentive.
> 4. Test the "200 MWh every evening" claim.
> 5. State what evidence would show the spending is needed.

> [!check]- Answer & Why  
> **1. Growth:** $90/500 = 18\%$ with the battery, 0% without. This is a flag to investigate.
>
> **2. First year:** return $90 \times 7.5\% = 6.75$, depreciation $90/15 = 6$, and upkeep 1, for **$13.75 million**.
>
> **3. Incentive:** the level yearly cost of owning is $90 \times 0.1133 + 1 \approx 11.2$ million, against $8 million for the contract. Owning puts $90 million into rate base and pays shareholders $45 \times 10\% = 4.5$ million in year one. The contract pays them no return. The utility is pulled toward the option that costs customers about $3.2 million more a year.
>
> **4. Physical claim:** the battery can take at most 50 MW in any hour, so it charges $40+50+50+30 = 170$ MWh. It delivers about $170 \times 0.85 = 145$ MWh, **not 200**. Its 200 MWh size is not what limits it on this day; the available surplus and the power rating are.
>
> The cost claim also depends on this. At 145 MWh every day, cost is about $212 per delivered MWh. At the claimed 200 MWh, it would look like about $153. Real use could be lower than 145, since not every day is like this one.
>
> **5. Evidence of need:**
>
> - **Cause:** which specific reliability failure would the battery prevent?
> - **Need:** a shortfall in particular hours, with its MW, duration, and frequency. Curtailment alone shows surplus energy, not an evening shortage.
> - **Alternatives:** why owning beats the $8 million contract, including performance and risk.
> - **Timing:** the first year the shortfall appears, and the battery's state of charge when it does.
>
> A sound conclusion is **"need and ownership not yet shown,"** not "batteries are wasteful."

---

### Retention Anchors

**Core primitives**

- **Incentive trace:** item → booking → what the utility earns → evidence of need.
- **Rate-base growth check:** compare growth with and without the proposal against growth in what it serves.
- **Four evidence questions:** cause, need, alternatives, timing.

**Causal edges**

- Capital spending → rate base → return.
- Allowed return above the real cost of money → pull toward building.
- Stated purpose ≠ demonstrated need.

**Boundary conditions**

- If the allowed return is close to the real cost of money, the pull is weak. If it is below, the utility may avoid investing.
- Caps, treating capital and operating spending alike, and performance rewards can change the pull, so check which rules apply.
- A large rate-base jump is a reason to ask questions, not a finding of imprudence.
- Level yearly comparisons are fair only if the options deliver the same service over the same period.
