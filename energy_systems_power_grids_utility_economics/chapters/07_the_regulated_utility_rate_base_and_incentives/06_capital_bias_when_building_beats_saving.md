## Capital Bias: When Building Beats Saving

### Advance Organizer

You have built a **revenue requirement**, the yearly total that customers must pay. It adds up operating costs (repaid at cost), **depreciation** (yearly payback of what was invested) and the **allowed return** on the **rate base** (investment not yet paid back).

This unit asks what that formula encourages a utility to *choose*. It links two earlier ideas: people respond to what they gain and give up, and the allowed return may differ from what investors actually require. It gives you a tool for reading any proposal to spend money on the grid: **who gains if the answer is "build"?**

### The problem on Elm Street

On hot days, rooftop solar fades in late afternoon while air conditioners keep running. Elm Street's **substation** (the fenced yard of transformers that feeds the neighborhood) can safely carry 100 megawatts (MW).

| Hour starting | Forecast demand | Above the 100 MW limit |
| --- | --- | --- |
| 17:00 | 96 MW | 0 MW |
| 18:00 | 104 MW | 4 MW |
| 19:00 | 110 MW | 10 MW |
| 20:00 | 106 MW | 6 MW |
| 21:00 | 98 MW | 0 MW |

If nothing changes, equipment overheats or protection disconnects it, and homes go dark. This is a local form of **congestion**: a limit on one piece of equipment stops power from reaching people who want it.

The utility's filing to the commission lists two fixes:

|  | Fix A: expand the substation | Fix B: pay households to shift use |
| --- | --- | --- |
| What happens | New equipment raises the limit | Homes cool early and delay car charging and laundry |
| Cost | $40 million, once | $3.5 million per year |
| Accounting | Capital: **added to rate base** | Operating expense: **repaid at cost** |
| Duration | 20 years | 20 years |

Fix B must remove 10 MW in the worst hour and 4 + 10 + 6 = 20 megawatt-hours (MWh) across the evening. That use must move to hours with enough room, such as late night or midday. For this example, assume both fixes keep the lights on equally well.

> [!question] Entry Prediction  
> The commission allows an **8%** return on rate base. Investors would actually supply the money for **7%**. Commit to two answers: which fix costs customers less, and which does a utility seeking value for its owners prefer?

> [!check]- Answer & Why  
> Customers pay less with **Fix B**, but the utility's owners gain more from **Fix A**. Fix A creates investment that earns 1 percentage point more than the money costs. Fix B hands $3.5 million in and $3.5 million out, leaving nothing extra. The numbers follow below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: See the asymmetry

<!-- tapestry-visual:start id=ch07.it06.v1 -->
![Side-by-side view of one overloaded neighborhood. On the left, a new substation is built next to a tall stack of blocks. On the right, households shift their evening electricity use and no stack appears.](Attachments/ch07_it06_v1.jpg)
*One problem, two fixes: only building enlarges the pile that earns a return.*
<!-- tapestry-visual:end id=ch07.it06.v1 -->

The **earning asset pile** in the picture is the rate base. The picture has limits: the pile is not cash in a vault. It is a record of investment not yet paid back, it shrinks every year with depreciation, and only the return *above the cost of money* is a true gain.

#### Step 2: Worked example, year one

Elm's investors fund the utility half with debt at 5% and half with **equity** (owners' money).

| Step | Calculation | Why this step |
| --- | --- | --- |
| Allowed return | half × 5% + half × 11% = **8%** | What the commission lets the utility collect |
| True cost of money | half × 5% + half × 9% = **7%** | What investors need, given their other opportunities |
| Fix A depreciation | $40M ÷ 20 = $2.0M | Pays investors back one slice |
| Fix A return | 8% × $40M = $3.2M | Paid on the amount still invested |
| **Fix A customer charge** | **$5.2M** | Depreciation plus return |
| **Fix B customer charge** | **$3.5M** | Expense passed through, no return |
| Fix A owners' gain | (8% − 7%) × $40M = **$0.4M** | The return beyond what the money costs |
| Fix B owners' gain | **$0** | No investment, so nothing to earn on |

(M means million.) The $3.2 million return is not all gain. $2.8 million of it simply covers the cost of money.

#### Step 3: Worked example, all 20 years

Fix A's rate base falls from $40M to $38M, then $36M, and so on. Each year's gain is 1% of what remains. We convert future amounts to **present value** (worth today), using 7%.

| Over 20 years, in today's money | Fix A | Fix B |
| --- | --- | --- |
| Customers pay | $42.7M | $37.1M |
| Cost of doing the job | $40.0M | $37.1M |
| Owners' gain above cost of money | **$2.7M** | **$0** |

Customers pay about $5.6 million more under Fix A, and Fix A is the one that rewards the owners. Fix A's yearly charge does drop below $3.5 million from year 12, as its rate base shrinks. That is why you compare the whole life and not one year.

#### Step 4: The abstract rule

$$
\text{Owners' gain} = \sum_{t=1}^{N} \frac{(r_a - r_c)\,B_t}{(1+r_c)^t}
$$

Read it as: for each year $t$ up to $N$, take the rate base $B_t$, multiply by the allowed return $r_a$ minus the true cost $r_c$, convert to today's money, and add up the years.

| Condition | A dollar added to rate base is worth to owners | Tendency |
| --- | --- | --- |
| $r_a > r_c$ | More than a dollar | Lean toward building |
| $r_a = r_c$ | Exactly a dollar | No pull either way |
| $r_a < r_c$ | Less than a dollar | Lean away from investing |

### First-Principles Mechanism & Misconceptions

Three ideas name what you just saw.

- The **capital versus operating spending incentive** is the unequal treatment: capital spending enters rate base and earns a return, while operating spending is only repaid.
- The **Averch–Johnson effect** is the result, described by two economists in 1962: when the allowed return exceeds the cost of capital, a regulated firm tends to use more capital than the cheapest way of serving customers would need.
- A **non-wires alternative** is anything that does the job of a new line or substation upgrade without building it, such as paying households to shift use.

#### Misconception 1: "Rate-of-return regulation rewards using capital efficiently"

> [!question] Predict  
> Two utilities build identical substations with identical service. One spends $40M and the other $50M. The commission approves both, with returns as above. Whose owners gain more?

> [!check]- Answer & Why  
> **The $50M utility.** Its first-year gain is 1\% × $50M = $0.5M, against $0.4M.
>
> **Refute:** The regulation sets the *percentage*. It does not reward achieving the same service with fewer dollars.
>
> **Repair:** Restraint has to come from outside the formula. The **prudence** test (was the spending reasonable?), the **used-and-useful** test (does the asset serve customers?) and **disallowance** (refusing to let customers pay) can block waste. But the commission usually knows less about the options than the utility does, and a working substation can look reasonable even when a cheaper fix was available.

#### Misconception 2: "The cheapest fix for customers is also the most profitable"

> [!question] Predict  
> Suppose Fix B's price falls to $2.5M per year, making it far cheaper. Does the utility's preference flip?

> [!check]- Answer & Why  
> **No, not on return alone.** Fix B's owners' gain is still $0 and Fix A's is still $2.7M.
>
> **Refute:** Customer cost depends on the *whole charge*. Owner gain depends on *rate base × the return gap*. These are different quantities and can rank the options in opposite order.
>
> **Repair:** Ask the two questions separately: what will customers pay for each option, and what will owners gain from each?

#### Boundaries of the rule

- It describes a **pull**, not proof that any particular project is wasteful. Intervenors, disallowance risk or a settlement can counter it.
- The alternative must truly work. Households may respond less than forecast on the hottest evening, so reliability evidence matters.
- The true cost of capital cannot be read off a meter. It has to be estimated, and experts disagree.
- A utility can also build too little, for instance when permits are hard to get.

#### What real data show

A study of US electricity and gas utilities published in 2026 found that allowed returns on equity sat well above several cost-of-capital benchmarks. It also found that each extra percentage point of return on equity went with 2% to 4% more capital assets. Earlier evidence for the effect had been mixed. The authors also conclude that most of the excess cost to customers comes from the high return itself, with the extra building a fairly modest part. [escholarship](https://www.escholarship.org/uc/item/80m5j9vs.pdf)

### Contrasting Cases

| Case | Relieves Elm's overload? | Adds rate base? | What it teaches |
| --- | --- | --- | --- |
| Expand the substation | Yes | Yes | The conventional wires fix |
| Pay households, as an expense | Yes, if they respond | No | Non-wires, with no owner gain |
| Utility-owned battery beside the substation | Yes, if it can deliver 10 MW and 20 MWh | Yes | Non-wires does **not** mean non-capital |
| **Non-example:** cheap solar farm across the region | No | Depends on owner | Not an alternative at all |

The battery is not a fuel tank that fills itself. It must be recharged in hours with spare room, and at 85% round-trip efficiency, delivering 20 MWh takes about 23.5 MWh of charging.

The solar farm may have a low **levelized cost of electricity** (average cost per MWh over its life). But its power must still pass through Elm's overloaded substation, and it fades as the evening peak arrives. A low average cost says nothing about whether it solves *this* bottleneck.

#### A real non-wires case

In 2014, New York regulators approved Con Edison's Brooklyn/Queens program to address local overloads. It involved about 52 MW of non-traditional measures, spending capped at $200 million, and an estimated traditional alternative of roughly $1 billion. [breakingenergy](https://breakingenergy.com/?p=29468)

Notice the accounting. The commission allowed Con Edison to earn a regulated return on the program spending, recovered over 10 years, plus a possible bonus on equity return. So this is not a story of a utility volunteering to earn nothing. The regulator changed what the cheaper option paid. [breakingenergy](https://breakingenergy.com/?p=29468)

### Exit Check (Unassisted Production)

#### Faded example

A utility can relieve a local line with a **$20M upgrade** (10-year life) or a **$2M per year** program for 10 years. Allowed return is **9%** and true cost is **7%**.

> [!question] Complete the missing steps
>
> 1. Find Fix A's first-year customer charge.
> 2. Find the owners' first-year gain under each option.
> 3. Over 10 years, owners' gain from building is worth $1.7M today. One dollar a year for 10 years is worth $7.02 today. What do customers pay for each option, in today's money?

> [!check]- Answer & Why
>
> 1. Depreciation $2.0M + return 9\% × $20M = $1.8M gives **$3.8M**.
> 2. Building: (9% − 7%) × $20M = **$0.4M**. Program: **$0**, because it adds no rate base.
> 3. Building: $20M cost + $1.7M gain = **$21.7M**. Program: $2M × 7.02 = **$14.0M**. Building costs customers about $7.7M more, yet it is the option that rewards owners.

#### Mechanism recall

> [!question] From memory  
> Explain, as a causal chain, why an allowed return above the cost of capital can raise bills. What changes if the two are equal?

> [!check]- Answer & Why  
> Allowed return exceeds cost → each added rate-base dollar is worth more than a dollar to owners → the utility leans toward capital fixes → it may pass over a cheaper expense-based fix → customers pay more. If the two are equal, the return only covers the cost of money, so this pull disappears. It does not guarantee the utility will pick the cheapest fix; it just no longer gains from the costlier one.

#### Discrimination

> [!question] Classify each response to an overloaded transformer  
> (i) A larger transformer. (ii) A utility-owned battery. (iii) Yearly payments to a factory to pause a process each evening. (iv) A cheaper power contract with a wind farm 200 km away.
>
> Which are non-wires alternatives, and which add rate base under this unit's accounting?

> [!check]- Answer & Why  
> (i) A wires fix; adds rate base. (ii) Non-wires; adds rate base. (iii) Non-wires; adds none, because it is an operating expense. (iv) Neither a fix nor a non-wires alternative: cheaper energy still has to cross the same transformer.

#### Novel transfer

> [!question] Storm blackout case  
> After a storm blackout, a utility proposes burying a rural line for $30M (30-year life). An intervenor proposes stronger yearly tree trimming for $2M per year. Allowed return is 9% and true cost is 7.5%. Which does the incentive favor, and can you conclude that burying is wasteful?

> [!check]- Answer & Why  
> The incentive favors **burying**. Its first-year charge is $1M depreciation + $2.7M return = $3.7M, including a 1.5\% × $30M = **$0.45M** gain to owners. Trimming is charged at $2M with no gain.
>
> You **cannot** yet call burying wasteful. The two may not prevent the same outages. You would need the post-mortem's cause (were falling trees actually the trigger?), expected outages and repair times under each option, and whole-life costs. The incentive tells you where to look harder, not what the answer is.

#### Spiral link: the allowed return

> [!question] Turn the dial  
> At Elm, what happens if the commission cuts the allowed return to 7%? To 6%, with the true cost still 7%?

> [!check]- Answer & Why  
> At **7%**, the owners' gain from Fix A is zero, so the tilt toward building is gone. At **6%**, building loses value: investors give up 7% elsewhere to earn 6%. The utility now has a reason to delay even a needed substation, which can raise blackout risk. The goal is a return that matches the cost of money, not the lowest possible return.

### Retention Anchors

**Primitives**

- **Capital vs. operating spending incentive:** capital earns a return; expense is only repaid.
- **Averch–Johnson effect:** an allowed return above the cost of capital tilts a utility toward extra capital.
- **Non-wires alternative:** does a wires upgrade's job without that upgrade. It may or may not add rate base.

**Causal edges**

- Allowed return above cost → rate base creates owner gain → capital options favored → customers can pay more.
- Return equal to cost → no tilt. Return below cost → pressure to underinvest.
- Prudence review and intervenors can counter the pull, but must show that an alternative would work.

**Refuted**

- "Rate-of-return regulation rewards capital efficiency." It limits the percentage, while more approved capital can mean more gain.
- "The cheapest fix is the most profitable." Customer cost and owner gain are separate calculations.
- "A low average generation cost solves a local bottleneck." Place and timing still decide.
