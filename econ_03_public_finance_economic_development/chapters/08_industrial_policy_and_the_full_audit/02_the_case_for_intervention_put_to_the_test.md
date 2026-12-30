## The Case for Intervention, Put to the Test

### Advance Organizer

In *Protected Industries, Opposite Fates*, shielded industries ended up in very different places. This unit gives you a way to judge a proposal **before** its fate is known.

The pitch usually sounds like this: "Our new industry loses money today, but it will learn. Support it now and the country wins later."

You already own two of the tools needed:

- **Spillovers** (from *Spillovers and Corrective Prices*): when an activity benefits people who don't pay for it, the market tends to produce too little of it.
- **Present value** (from *Growth, Interest, and the Value of Later Money*): money arriving later is worth less today, so $X in year $t$ is worth $X/(1+r)^t$ now, where $r$ is the interest rate.

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. Two new firms each lose money while learning. Firm A's improved methods stay inside Firm A. Firm B's engineers leave and carry the methods to other local firms. Which has the stronger case for public support?
> 2. Support costs $100m today. The industry survives and returns $150m, all of it six years from now. The interest rate is 10%. Was the support worth it?

> [!check]- Answer & Why
>
> 1. **Firm B.** Firm A collects the reward for its own learning, so it already has a reason to pay for it. Firm B creates value that it cannot charge for.
> 2. **No.** $150/1.1^6 = 150/1.772 \approx \$84.7\text{m}$, which is less than $100m. Survival and even a larger dollar total are not enough.

### Intuition to Formalism

#### Scene 1: a battery workshop gets better

A new plant makes battery packs. The same pack can be bought from abroad for $90. This is the **world price**.

| Total packs ever made | Cost per pack | Compared with $90 |
| --- | --- | --- |
| 1,000 | $125 | loses |
| 2,000 | $100 | loses |
| 4,000 | $80 | competes |

Each time total experience doubles, cost falls 20%: $125 \times 0.8 = 100$, then $100 \times 0.8 = 80$. Workers make fewer mistakes and managers fix bottlenecks. Falling cost from accumulated production is **learning-by-doing**.

Now ask who gets the benefit of that learning.

```mermaid
flowchart TD
    A["Plant produces today at a loss"] --> B["Experience lowers cost"]
    B --> C["Stays inside the plant"]
    B --> D["Spreads to other firms"]
    C --> E["Plant earns it back later"]
    E --> F["Investors have a reason to fund it"]
    D --> G["Others gain without paying"]
    G --> H["Plant invests less than society would want"]
```

A **learning-by-doing spillover** is the part of this learning that lowers costs for *other* firms that did not pay for it. It is an external benefit created by producing.

The left branch is ordinary investment. A firm that loses now and profits later needs money up front, not necessarily government help. (This assumes lenders will fund a sound plan. A claim that they won't is a different argument and needs its own evidence.)

A real measurement shows both branches at once. In memory chips from 1974 to 1992, costs showed average learning rates of 20 percent, and a firm learned three times as much from its own extra output as from another firm's. The same study found that learning crossed national borders just as readily as it passed between firms in one country. A country paying for that learning would share the benefit with foreigners. [econpapers.repec.org](https://econpapers.repec.org/RePEc:ucp:jpolec:v:102:y:1994:i:6:p:1200-1227)

#### Scene 2: the warehouse and the mango farmers

Farmers would plant export mangoes if there were a cold warehouse nearby. An investor would build the warehouse if there were enough mangoes. A warehouse cannot be imported. Payoffs are in $ millions of present value, written as (warehouse owner, farmers):

|  | Farmers plant | Farmers don't plant |
| --- | --- | --- |
| **Warehouse built** | (+20, +30) | (−40, 0) |
| **Not built** | (0, −25) | (0, 0) |

Both investing creates 50 of value. But if nothing exists yet, neither side wants to move first, so both can stay at zero.

This is a **coordination failure**: everyone would gain by moving together, but no one is willing to move alone. Nobody needs to learn anything here.

A fix can be cheap. Suppose the government credibly promises to cover the owner's loss if farmers don't plant. The owner now cannot lose, so builds. Farmers see the warehouse and plant. The promise is never paid.

The problem would not need government if one firm could own both sides, if the parties could sign an enforceable joint contract, or if the missing piece could simply be bought from abroad.

#### The abstract rule: three gates

The **infant-industry payoff test** asks whether temporary support for a young ("infant") industry pays off. First name the reason the market gets it wrong. Then clear two further gates, which economists often call the Mill and Bastable tests.

```mermaid
flowchart TD
    P["Proposal to support an industry"] --> Q1{"Gate 1: a named market failure?"}
    Q1 -->|No| X["Reject the stated case"]
    Q1 -->|"Spillover or coordination"| Q2{"Gate 2: stands alone after support ends?"}
    Q2 -->|No| X
    Q2 -->|Yes| Q3{"Gate 3: PV of gains exceeds PV of costs?"}
    Q3 -->|No| X
    Q3 -->|Yes| Y["Case passes, if the estimates hold"]
```

**Gate 2** means that without any support, the industry's cost per unit $c$ is no higher than the world price $P_w$.

**Gate 3** compares two present values. For each year $t$, with quantity $Q_t$:

$$
\text{Cost during support} = (c_t - P_w)\,Q_t + m \times S_t
$$

$$
\text{Gain afterwards} = (P_w - c_t)\,Q_t + E_t
$$

- $S_t$ is the subsidy paid.
- $m$ is the extra damage from raising each public dollar (the deadweight loss of the taxes).
- $E_t$ is the spillover benefit to other firms.

Why isn't the whole subsidy a cost? Most of it is a **transfer** from taxpayers to the firm. What society actually loses is the extra resources used to make something that could have been bought for less, plus the damage done by raising the money.

Count only gains that **would not have happened anyway**.

### Worked Example: the battery plant, fully audited

This is a fresh set of assumed numbers. The plant makes 1 million packs a year, so every $1 per pack equals $1m. The world price is now $100. The subsidy covers the gap in years 1 and 2. Also, $m = 0.20$, $r = 10\%$, and the plant is obsolete after year 5. Each year from 3 to 5, its experience saves other local firms $15m.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 345" role="img" aria-label="Cost per pack above the world price in years 1 and 2 and below it in years 3 to 5, with spillover benefits shown separately" style="width:100%;max-width:640px;font-family:sans-serif;font-size:13px">  
<title>Battery plant cost gap (svg_diagram)</title>  
<text x="320" y="20" text-anchor="middle" fill="currentColor" font-weight="bold">Gap against the world price (svg_diagram)</text>  
<rect x="90" y="60" width="80" height="120" fill="`#d9534f`" fill-opacity="0.55" stroke="`#d9534f`" />  
<rect x="190" y="140" width="80" height="40" fill="`#d9534f`" fill-opacity="0.55" stroke="`#d9534f`" />  
<rect x="290" y="180" width="80" height="20" fill="`#2e9e6b`" fill-opacity="0.55" stroke="`#2e9e6b`" />  
<rect x="390" y="180" width="80" height="40" fill="`#2e9e6b`" fill-opacity="0.55" stroke="`#2e9e6b`" />  
<rect x="490" y="180" width="80" height="40" fill="`#2e9e6b`" fill-opacity="0.55" stroke="`#2e9e6b`" />  
<line x1="70" y1="180" x2="600" y2="180" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="600" y="172" text-anchor="end" fill="currentColor">World price $100</text>  
<text x="130" y="52" text-anchor="middle" fill="currentColor">cost $130</text>  
<text x="130" y="125" text-anchor="middle" fill="currentColor">$30m</text>  
<text x="230" y="132" text-anchor="middle" fill="currentColor">cost $110</text>  
<text x="230" y="165" text-anchor="middle" fill="currentColor">$10m</text>  
<text x="330" y="216" text-anchor="middle" fill="currentColor">$95: +$5m</text>  
<text x="430" y="236" text-anchor="middle" fill="currentColor">$90: +$10m</text>  
<text x="530" y="236" text-anchor="middle" fill="currentColor">$90: +$10m</text>  
<text x="130" y="256" text-anchor="middle" fill="currentColor">Year 1</text>  
<text x="230" y="256" text-anchor="middle" fill="currentColor">Year 2</text>  
<text x="330" y="256" text-anchor="middle" fill="currentColor">Year 3</text>  
<text x="430" y="256" text-anchor="middle" fill="currentColor">Year 4</text>  
<text x="530" y="256" text-anchor="middle" fill="currentColor">Year 5</text>  
<text x="270" y="293" text-anchor="end" fill="currentColor">Spillover to other firms</text>  
<rect x="290" y="268" width="80" height="40" fill="none" stroke="`#2e9e6b`" stroke-width="2" stroke-dasharray="5 3" />  
<rect x="390" y="268" width="80" height="40" fill="none" stroke="`#2e9e6b`" stroke-width="2" stroke-dasharray="5 3" />  
<rect x="490" y="268" width="80" height="40" fill="none" stroke="`#2e9e6b`" stroke-width="2" stroke-dasharray="5 3" />  
<text x="330" y="293" text-anchor="middle" fill="currentColor">+$15m</text>  
<text x="430" y="293" text-anchor="middle" fill="currentColor">+$15m</text>  
<text x="530" y="293" text-anchor="middle" fill="currentColor">+$15m</text>  
<text x="320" y="335" text-anchor="middle" fill="currentColor">Above the line: extra cost. Below the line: the plant's own gain.</text>  
</svg>

**Step 1. Name the failure.** Local firms gain $15m a year without paying. That is a learning spillover. *Why first:* without it, there is no stated reason the plant's investors would undervalue the project.

**Step 2. Check that it stands alone.** From year 3, cost is $95 and then $90, below $100. *Why:* an industry that always needs support never reaches the payoff phase.

**Step 3. Price the costs.** Year 1 costs $30 + 0.2 \times 30 = 36$. Year 2 costs $10 + 0.2 \times 10 = 12$.

$$
PV_{cost} = \frac{36}{1.1} + \frac{12}{1.21} = 32.7 + 9.9 = 42.6
$$

**Step 4. Price the gains.** *Why discount:* these arrive later than the costs.

| Year | Discount factor $1/1.1^t$ | Own gain, PV | Spillover, PV |
| --- | --- | --- | --- |
| 3 | 0.751 | $5 \to 3.8$ | $15 \to 11.3$ |
| 4 | 0.683 | $10 \to 6.8$ | $15 \to 10.2$ |
| 5 | 0.621 | $10 \to 6.2$ | $15 \to 9.3$ |
| **Total** |  | **16.8** | **30.8** |

**Step 5. Judge.** Total gains are $16.8 + 30.8 = 47.6$, above costs of 42.6. **It passes by about $5m.**

**Step 6. Find what would overturn it.** The spillover must cover $42.6 - 16.8 = 25.8$. The three discount factors add to 2.055, so the break-even spillover is $25.8/2.055 \approx \$12.6\text{m}$ a year. The verdict depends heavily on a number that is hard to measure.

Notice the pattern. The plant alone would be a bad private investment, with gains of 16.8 against its own discounted losses of about 35.5. Society can still come out ahead because others gain too.

> [!question] Faded Example: finish the audit  
> A motor plant has a learning spillover (gate 1) and is cheaper than imports from year 2 (gate 2).
>
> - Year 1: cost gap $20m, subsidy $20m, $m = 0.25$.
> - Years 2 and 3: own gains $6m and $8m. Spillover $9m in each year.
> - Discount factors: year 1 = 0.909, year 2 = 0.826, year 3 = 0.751.
>
> The first step is done: year 1 cost is $20 + 0.25 \times 20 = 25$. (a) Does it pass gate 3? (b) Now suppose half the spillover goes to foreign firms, and you judge from the country's point of view.

> [!check]- Answer & Why  
> (a) Cost PV is $25 \times 0.909 = 22.7$. Own gains are $6 \times 0.826 + 8 \times 0.751 = 11.0$. Spillover is $9 \times (0.826 + 0.751) = 14.2$. Total gains of 25.2 exceed 22.7, so it **passes**.
>
> (b) The home spillover halves to 7.1. Gains become $11.0 + 7.1 = 18.1$, below 22.7, so it **fails** for this country. The world may still gain, but this country's taxpayers would be paying partly for other countries' benefit.

### First-Principles Mechanism & Misconceptions

#### Why the market can fall short

A firm invests when **its own** returns beat its costs. A spillover is a return that lands on someone else's books. So some projects are worth doing for society but not for the firm.

From the corrective-price rule, the matching support is a subsidy sized to the **external benefit**. It should not be sized to however large the firm's loss happens to be.

Three conditions limit the case:

- **Learning usually flattens.** Each new 20% cut needs another doubling, which takes more and more output.
- **The target moves.** Foreign producers learn too, so $P_w$ may fall while the infant is catching up.
- **Support can weaken the push to learn.** A firm guaranteed its home market may feel little pressure to cut cost. Having to sell abroad (export discipline) tests whether learning is real.

#### Misconception 1: "Any industry that learns deserves protection"

**Predict.** A call centre halves its handling time over three years. Should imports of call services be restricted to help it?

**Refute.** Almost every activity involves learning. If the call centre keeps the improvement, its own future profits already reward it. Restricting imports would make local buyers pay for something the firm had reason to do anyway.

**Repair.** Ask: *who benefits from the learning without paying?* Learning alone does not open gate 1. A measured spillover can.

#### Misconception 2: "It survived, so the support was worth it"

**Predict.** A protected industry now exports. Is the case closed?

**Refute.** Exporting speaks to gate 2 only. In the entry example, $150m returned on $100m still lost in present value. The industry might also have appeared later without support, so only the *head start* counts as a gain.

**Repair.** Compare the discounted gains **over what would have happened anyway** with the discounted costs.

### Contrasting Cases

**France, cotton spinning.** The Napoleonic wars cut some regions of the French Empire off from British competition more than others. The better-shielded regions expanded machine spinning more, and remained more active in it over the long run. Their higher industrial output per person lasted into the second half of the 1800s, but not beyond. The author also notes that France already had the underlying conditions that made the new technology profitable once British competition was held back. [aeaweb](https://www.aeaweb.org/doi/10.1257/aer.20151730)[cepr](https://cepr.org/article/temporary-protection-and-technology-adoption-evidence-napoleonic-blockade)

**United States, tinplate.** After the 1890 tariff (a tax on imports), a domestic industry took off. Douglas Irwin estimated that without the tariff, production would still have started about ten years later, as local input prices fell toward British ones. The tariff sped things up, but did not pass a cost-benefit test. [econpapers.repec.org](https://econpapers.repec.org/RePEc:nbr:nberwo:6835)

**Brazil, microcomputers.** Producers were strongly protected until 1990. They improved quickly, but their best price-for-performance usually trailed world markets by three to five years. Buyers' losses were large, approaching 20% of what the country spent on microcomputers. [kellogg.northwestern.edu](https://www.kellogg.northwestern.edu/faculty/research/detail/1995/measuring-the-performance-of-a-protected-infant-industry-the)

| Case | Gate 2: stands alone? | Gate 3: worth it? | Lesson |
| --- | --- | --- | --- |
| French cotton | Largely yes | Not settled by this evidence | Temporary shelter *can* work |
| US tinplate | Yes | No, on Irwin's estimate | Success can cost too much |
| Brazil computers | Had not caught up | Doubtful, given large buyer losses **[Inference]** | Fast progress can still be too slow |
| **Non-example:** call centre | Yes | Not a public question | Private learning is not a market failure |

Protection does not reliably build competitive industries, and it does not always fail. You have to run the gates each time.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why learning-by-doing by itself does not justify support, and what has to be added. Then list the three gates.

> [!check]- Answer & Why  
> Learning the firm keeps is rewarded through its own later profits, so it already has a reason to invest. A case needs a failure such as learning that spreads to non-payers, or a coordination failure.
>
> The gates are: (1) name the failure, (2) stand alone at the world price without support, (3) discounted gains exceed discounted costs, counted against what would have happened anyway.

> [!question] 2. Discrimination  
> Label each claim as a spillover, a coordination failure, or neither as stated.
>
> - A. A software firm loses money while its staff, who stay for years, learn its own system.
> - B. An airline won't open an island route without hotels, and no one will build hotels without flights.
> - C. The first flower exporter works out how to grow for foreign buyers, and neighbouring farms copy it.
> - D. "This car plant will employ 5,000 people."

> [!check]- Answer & Why
>
> - **A: neither.** The firm keeps the learning.
> - **B: coordination failure.** Each side's investment pays only if the other moves.
> - **C: spillover.** Neighbours gain knowledge without paying for it.
> - **D: neither as stated.** Those workers may have had other productive jobs (opportunity cost). No market failure has been identified.

> [!question] 3. Novel transfer  
> A government plans to block scooter imports for eight years. Domestic cost starts at $1,500 and falls 10\% with each doubling of total output. Four doublings are expected. The world price is $1,000. In present value, the full social cost is $500m, the industry's own later gains are $200m, and home spillovers are estimated at $150m to $400m. The support will be paid for through higher scooter prices, and riders have few other ways to get around.
>
> (a) Does it stand alone? (b) What if the world price falls 5% over those years? (c) Judge gate 3. (d) Who mainly bears the cost?

> [!check]- Answer & Why  
> (a) $1500 \times 0.9^4 = 1500 \times 0.6561 \approx \$984$. It clears $1,000, but only barely.
>
> (b) The world price becomes $950, below $984, so it **fails gate 2**. The $200m of own gains can no longer be relied on.
>
> (c) Even with the price at $1,000, spillovers must be at least $500 - 200 = \$300\text{m}$. The estimated range runs both below and above that, so the case is **not established**. Better spillover evidence could change the call.
>
> (d) Mostly riders. Their demand is inelastic because they have few outside options. It makes no difference that no law calls this a tax on riders.

> [!question] 4. Spiral link: corrective prices and present value  
> (a) In a different plant, each pack loses $30 today and creates $8 (present value) of benefit for other firms. What per-pack subsidy does the corrective-price rule support? Will that alone get the pack made?
>
> (b) Redo the worked battery example at $r = 20\%$. Discount factors for years 1 to 5 are 0.833, 0.694, 0.579, 0.482, 0.402.

> [!check]- Answer & Why  
> (a) **$8**, the external benefit. The pack gets made only if the firm's own future learning gains are worth at least $30 - 8 = \$22$. A $30 subsidy would pay more than the spillover justifies.
>
> (b) Costs are $36 \times 0.833 + 12 \times 0.694 \approx 38.3$. Own gains are about 11.7 and spillovers about 21.9, for a total of 33.7. It now **fails**. Costs come early and gains come late, so a higher interest rate shrinks the gains more.

### Retention Anchors

**Primitives**

- **Learning-by-doing spillover:** one firm's production experience lowers others' costs without payment.
- **Coordination failure:** all gain by moving together, none by moving alone.
- **Infant-industry payoff test:** name the failure, stand alone, pay back in present value.

**Causal edges**

- Benefit lands on others → firm undercounts it → too little investment → a subsidy sized to that benefit can help.
- Each side waits for the other → nothing gets built → a credible guarantee or joint plan can move both.
- Costs early, gains late → higher $r$ → weaker case.
- Spillovers leak abroad → smaller national gain.

**Refuted**

- "It learns, so protect it." Private learning is ordinary investment.
- "It survived, so it paid." Survival ignores timing, cost and what would have happened anyway.
- "Protection builds competitive industries." Sometimes it does, and the record includes costly successes and lags that did not close.
