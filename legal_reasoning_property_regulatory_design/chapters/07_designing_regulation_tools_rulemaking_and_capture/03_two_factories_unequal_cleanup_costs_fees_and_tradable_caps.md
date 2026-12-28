## Two Factories, Unequal Cleanup Costs: Fees and Tradable Caps

### Advance Organizer

A county air agency wants factory smoke cut in half. Two factories each release 6 tons a year, 12 in total, and the target is 6. The draft regulation says each must cut 3 tons. Brook Foundry protests that its cleanup is far more expensive than Ashby Paint's. The agency replies that equal cuts are fair and get the job done.

**Goal.** You will work out who cuts, and who pays, under three rules:

| Rule | What it says |
| --- | --- |
| **Uniform mandate** | Each factory must cut the same number of tons |
| **Per-unit pollution fee** | Pay a set price for every ton you still release |
| **Tradable permit cap** | A **permit** lets you release one ton. The agency issues a fixed number, and factories may buy and sell them |

**What you already have**

- **Incentives at the margin:** you act on one more unit when its benefit to you exceeds its cost.
- **Gains from exchange:** a voluntary trade can leave both sides better off when they value something differently.
- **Mandate, cap, or label:** a rule can require a technology, limit a result, or require that people be told something.

**When this procedure applies:** many tons of the same harm, sources whose costs of cutting differ, and emissions that someone can measure.

> [!question] Entry Prediction  
> Suppose the agency lets the factories trade permits for 6 tons in total. Will total smoke end up above 6 tons? And is "each cuts 3" the cheapest way to reach 6?

> [!check]- Answer & Why  
> Total smoke stays at 6 if the rule is enforced. A trade moves a permit from one factory to the other and creates no new one.
>
> Equal cuts are the cheapest only in special cases, such as when both factories face the same costs. If one can cut its next ton for less than the other, moving that cut to the cheaper factory gives the same smoke for less money.

### Conceptual Why + Worked Example

#### The cost of each next ton

Cleanup usually gets harder as you go. The first ton might need only a simple filter, while the last needs expensive equipment.

| Ton cut | 1st | 2nd | 3rd | 4th | 5th | 6th |
| --- | --- | --- | --- | --- | --- | --- |
| **Ashby** (cheaper cleaner) | $100 | $200 | $300 | $400 | $500 | $600 |
| **Brook** (costlier cleaner) | $300 | $600 | $900 | $1,200 | $1,500 | $1,800 |

#### Step 1: Price the uniform mandate

| Factory | Cuts | Cleanup cost |
| --- | --- | --- |
| Ashby | 3 | 100 + 200 + 300 = $600 |
| Brook | 3 | 300 + 600 + 900 = $1,800 |
| **Total** | **6** | **$2,400** |

*Why check further?* Brook's 3rd ton cost $900. Ashby could cut a 4th ton for $400. Move that one cut to Ashby and the smoke is unchanged, but $500 is saved.

#### Step 2: Find the cheapest split

Pick the six cheapest tons from **both rows together**: $100, $200, $300 (Ashby), $300 (Brook), $400 and $500 (Ashby).

Ashby cuts 5, Brook cuts 1, and the total cost is $1,500 + $300 = **$1,800**. That saves $600.

This is **cost-effective cutting**: reach the target at the lowest total cleanup cost, so the cheaper cleaner cuts more. You are done when no cut can be moved from one factory to the other to save money.

#### Step 3: Try a fee of $550 per ton

Each factory asks, ton by ton, "Is cutting this cheaper than paying the fee?"

- Ashby cuts five tons (each costs $500 or less) and pays the fee on the sixth, which would cost $600 to cut.
- Brook cuts one ton ($300) and pays on the other five, because its next cut costs $600.

*Why it works:* both compare their own costs with the **same price**. The agency reaches the cheapest split without ordering who cuts what, and without knowing either factory's costs, **if** it picks a suitable fee. Here any fee between $500 and $600 works.

| Factory | Cleanup | Fees paid | Total out of pocket |
| --- | --- | --- | --- |
| Ashby | $1,500 | 1 × $550 = $550 | $2,050 |
| Brook | $300 | 5 × $550 = $2,750 | $3,050 |

Cleanup still costs only $1,800. The $3,300 in fees is money moved to the government, not extra cleaning work. Yet **both factories pay more** than under the mandate. A rule can be cheapest overall and still be fought by everyone who must pay under it.

#### Step 4: Try a cap with trading

The agency issues 6 permits, 3 to each factory. Before any trade, each must cut 3, just like the mandate. Now they bargain over a right, as the neighbors did over quiet.

| Possible trade | Ashby's cost to cut one more | Brook's saving from cutting one less | Deal? |
| --- | --- | --- | --- |
| 1st permit | $400 | $900 | Yes |
| 2nd permit | $500 | $600 | Yes |
| 3rd permit | $600 | $300 | No |

```mermaid
flowchart LR
    C["Cap: 6 permits, 3 each"] --> A["Ashby: cheaper cleaner"]
    C --> B["Brook: costlier cleaner"]
    A -- "sells 2 permits" --> B
    B -- "pays $550 each" --> A
    A --> A2["Cuts 5, releases 1"]
    B --> B2["Cuts 1, releases 5"]
    A2 --> T["Total released: still 6"]
    B2 --> T
```

At $550 per permit:

| Factory | Cleanup | Permit money | Net cost | Better than mandate by |
| --- | --- | --- | --- | --- |
| Ashby | $1,500 | receives $1,100 | $400 | $200 |
| Brook | $300 | pays $1,100 | $1,400 | $400 |
| **Total** | **$1,800** | cancels out | **$1,800** | **$600** |

The $600 saved is the joint gain from exchange.

#### Step 5: Separate "who cuts" from "who pays"

When trading is cheap, the starting handout barely affects who cuts, but it strongly affects who pays. This is the Coase insight again.

| Starting position (price $550) | Ashby net cost | Brook net cost | Who cuts (Ashby / Brook) |
| --- | --- | --- | --- |
| 3 permits each | $400 | $1,400 | 5 / 1 |
| Ashby gets all 6 | gains $1,250 | $3,050 | 5 / 1 |
| Agency sells all 6 | $2,050 | $3,050 | 5 / 1 |

The last row matches the fee exactly.

A permit is also a narrow slice of rights, not total ownership of the air. It can be used or sold, but it covers only what the rule says it covers. In the US Acid Rain Program, power plants operated under a national cap, and each allowance (permit) stood for one ton of sulfur dioxide. [epa](https://www.epa.gov/archive/epapages/newsroom_archive/newsreleases/c6b805c81045387285256e60005b6a1f.html)

### Faded Example

Cedar Mill and Delta Works each release 5 tons. The target is 6 tons in total, so 4 tons must be cut.

| Ton cut | 1st | 2nd | 3rd | 4th | 5th |
| --- | --- | --- | --- | --- | --- |
| **Cedar** | $40 | $80 | $120 | $200 | $280 |
| **Delta** | $150 | $250 | $350 | $450 | $550 |

> [!question] Fill the missing steps
>
> 1. **Mandate (done for you):** each cuts 2. Cedar pays $120, Delta pays $400, total **$520**.
> 2. **Cheapest split:** Cedar cuts ___, Delta cuts ___, total cost ___.
> 3. **Fee:** any fee between ___ and ___ produces that split.
> 4. **Cap with 3 permits each:** ___ sells ___ permit(s) to ___.
> 5. **At a permit price of $175:** Cedar's net cost is ___ and Delta's is ___.

> [!check]- Answer & Why  
> 2. Cedar cuts **3**, Delta cuts **1**, at 40 + 80 + 120 + 150 = **$390**. These are the four cheapest tons across both rows.  
> 3. Between **$150 and $200**. The fee must be high enough to trigger the last wanted cut ($150) and too low to trigger the next unwanted one ($200).  
> 4. **Cedar sells 1 permit to Delta.** Cedar's 3rd cut costs $120 and saves Delta $250. A second trade fails, since Cedar's 4th cut costs $200 while Delta would save only $150.  
> 5. Cedar: $240 − $175 = **$65**. Delta: $150 + $175 = **$325**. Together $390, because the permit payment cancels out. Both beat the mandate.

### Boundary Conditions & Failure Modes

#### A fee fixes the price, a cap fixes the total

| Fee per ton | Tons cut (Ashby + Brook) | Tons released | Target of 6 |
| --- | --- | --- | --- |
| $350 | 3 + 1 = 4 | 8 | Missed |
| $550 | 5 + 1 = 6 | 6 | Met |
| $950 | 6 + 3 = 9 | 3 | Overshot, at higher cost |

A wrongly guessed fee misses the target. A cap holds the total, if enforced, but the permit price can turn out much higher than expected.

#### Location can matter

A total cap does not say **where** the smoke comes out. If Brook sits beside a school, buying permits keeps more smoke there. The agency may need a local limit as well. Under the Acid Rain Program, EPA stated that buying allowances never let a source break health-based air quality standards. [epa](https://www.epa.gov/archive/epapages/newsroom_archive/newsreleases/258fa4311d34c51685256fd30075ec65.html)

#### Unmeasured smoke

"Release no more than your permits" is only text if nobody measures releases or acts on violations. A stricter cap can even **lower** compliance: fewer permits usually means a higher price, so each unpermitted ton saves the cheater more. With the same weak checking, more firms may choose to break the rule.

#### Costly trading

Suppose arranging each permit trade costs $150. The first trade gains $500 and happens. The second gains only $100 and does not. Ashby then cuts 4 and Brook 2, and the starting handout now affects the final result.

#### Other limits

- **Same costs:** if both factories have identical rising costs, equal cuts are already cheapest.
- **All-or-nothing equipment:** if a machine cuts 5 tons or none, compare whole packages rather than single tons.
- **Wrong target:** cost-effective means cheapest for a chosen target. It does not show that 6 tons is the right target.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Elm and Fir  
> Each plant releases 4 tons. The cap is 4 tons in total.
>
| Ton cut | 1st | 2nd | 3rd | 4th |
| --- | --- | --- | --- | --- |
| **Elm** | $500 | $700 | $900 | $1,100 |
| **Fir** | $100 | $200 | $300 | $600 |
>
> (a) Compare the cost of equal cuts with the cheapest split. (b) Give a fee that works. (c) Elm is handed all 4 permits. Who cuts how much, and what is each plant's net cost at a permit price of $550?

> [!check]- Answer & Why  
> **(a)** Equal cuts (2 each): $1,200 + $300 = **$1,500**. Cheapest: Fir cuts 3 and Elm cuts 1, costing $600 + $500 = **$1,100**. The saving is $400. Fir is the cheaper cleaner, so it cuts more.
>
> **(b)** Any fee between **$500 and $600**, such as $550. It triggers Elm's 1st cut but not Fir's 4th.
>
> **(c)** The cuts are still Elm 1, Fir 3. Elm releases 3 tons and sells its spare permit to Fir, which releases 1. Elm: $500 − $550 = **a $50 gain**. Fir: $600 + $550 = **$1,150**. The handout changed who paid, not who cut.

> [!question] Transfer: the river in a dry summer  
> A regulation says: "No farm may pump more units of river water than the permits it holds. Permits may be sold." The total number of permits is capped. North Farm finds saving water very costly. South Farm can save it cheaply, but its pump has no meter and nobody inspects it. A household draws its water from the river just below North Farm's pump.
>
> What is likely to happen, who bears the risk, and what patch would you make? Name a limit of your patch.

> [!check]- Answer & Why  
> **Trade:** North will likely buy permits from South, because North values the water more.
>
> **Local risk:** even if the total holds, North pumps more just above the household, which may run short. The cap controls the amount across the river, not at each spot.
>
> **Enforcement:** South can sell permits and keep pumping. Actual use would then exceed the cap. This breaks the rule, and nothing in practice is likely to stop it.
>
> **Patch:** require a working, checked meter before a farm may hold or sell permits, and set a maximum for pumping at North's location.
>
> **Limits:** meters and checks cost money, and the local maximum may block trades that would have saved costs. It also protects only the spot it names. The household might also have a nuisance or water-rights claim; whether a permit affects that claim depends on the local law.

### Retention Anchors

**Decision triggers**

- "Everyone cuts the same amount": ask whether their next-ton costs differ.
- "Pay per ton": each source cuts while cutting is cheaper than the fee.
- "Permits may be sold": trade while the buyer's saving exceeds the seller's cost plus the cost of arranging the deal.

**Invariants**

- Trading moves permits; it does not create them.
- At the cheapest split, no cut can be shifted to save money.
- Permit payments between firms cancel in the total cleanup cost.

**Error traps**

- Treating equal cuts as equal or lowest cost.
- Assuming a fee guarantees a tonnage.
- Assuming a capped total protects every location.
- Confusing cleanup cost with the money a firm pays.
- Assuming a written or stricter cap will be obeyed without measurement and enforcement.
