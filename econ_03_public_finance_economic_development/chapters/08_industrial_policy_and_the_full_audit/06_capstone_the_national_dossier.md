## Capstone: The National Dossier

### Advance Organizer

**Goal.** You will take a *dossier*, meaning a bundle of linked government proposals, and judge who really pays, whether the debt path holds, and whether the plan leads into a growth trap.

**What you bring:**

- **Tax scoring:** who bears a tax, what it destroys, what it raises and who it is fair to.
- **Subsidy audit:** who captures a subsidy and what each *extra* unit costs.
- **Adjustment plan:** whether spending cuts or tax rises lower debt once the economy reacts.
- **Industrial policy audit:** whether support for an industry fixes a real failure with a suitable tool and a way out.

**When to use this:** whenever proposals share money, markets or risk. A budget speech is the usual example.

**Two new ideas:**

1. **Integrated judgment:** one verdict on burden, debt and growth traps, where each part is analysed under the conditions the *other parts* create.
2. **Confidence and reversal conditions:** how firm your verdict is, and the specific fact that would flip it.

**Quick word bank**

| Term | Plain meaning |
| --- | --- |
| Elasticity | How strongly quantity responds to price (percent for percent) |
| Primary balance | Revenue minus spending, leaving out interest |
| $r$ and $g$ | Interest rate on government debt, and growth rate of GDP in money terms |
| Contingent liability | A bill due only if something happens, such as a loan guarantee |
| Tariff | A tax on imports |
| Binding constraint | The shortage whose removal would raise growth most |
| Multiplier | GDP change per 1 unit of spending or tax change |

> [!question] Entry Prediction  
> A minister says: "Employers will pay a new wage levy. It funds a battery subsidy. A tariff protects battery makers. The budget impact is zero, so debt is safe."
>
> Debt is 60% of GDP, the primary balance is zero, $r = 6\%$ and $g = 4\%$. **What happens to the debt ratio next year? Which other claim do you distrust most?**

> [!check]- Answer & Why  
> The ratio **rises**, to $60 \times 1.06 / 1.04 \approx 61.2\%$.
>
> "No change to the primary balance" only means the package adds nothing new. Interest still grows the debt faster than the economy grows.
>
> "Employers will pay" is also only a statement about who sends the money. And the tariff may change who receives the subsidy, which you will see below.

---

### Conceptual Why + Worked Example

#### Start with what has happened

**The legal recipient need not be the winner.** France cut the value-added tax (a tax collected on sales) on sit-down restaurant meals in 2009. One study estimates that owners captured 41% of the cut, employees 25%, suppliers 16% and consumers only 19%. [cepr](https://cepr.org/article/assessing-incidence-value-added-taxes)

**Debt depends on the economy underneath it.**

- When Detroit filed for bankruptcy in 2013, its revenue had fallen over 20% since 2008, partly because a shrinking population cut the tax base. [en.wikipedia.com](https://en.wikipedia.com/wiki/Detroit_bankruptcy)
- For advanced economies in the post-2008 crisis, IMF economists found that bigger planned cuts and tax rises went with weaker growth than forecast. Their natural reading was that multipliers were larger than forecasters had assumed, especially early on. [imf](https://www.imf.org/external/pubs/cat/longres.aspx?sk=40200)

**Support for industry has had very different results.**

- In South Korea's 1973–79 heavy industry drive, targeted industries expanded output by more than 100% relative to other manufacturing. Exports were central to the programme, and firms buying from the targeted industries also benefited. [academic.oup.com](https://academic.oup.com/qje/article-pdf/140/3/1683/63400136/qjaf025.pdf)[ifo](https://www.ifo.de/DocDL/cesifo1_wp11388.pdf)
- Brazil reserved its computer market for local firms. A study of its microcomputers found that similar models cost 70 to 100 percent more than abroad, and the industry never caught up. [core](https://core.ac.uk/download/4837781.pdf)

These two differ in industry, period and much else, so they do not prove that one design feature caused the gap. They do show that protection or support **guarantees nothing**. Korea's output growth also does not by itself settle the net national gain.

#### Why the parts cannot be judged alone

Each verdict rests on inputs: how easily supply responds, how fast the economy grows, what lenders charge. One proposal can change the inputs of another. Judge them separately and you use numbers that will no longer be true once the whole package passes.

#### The routine: Link, Pay, Path, Trap, Call

1. **Link:** list the parts and draw what each changes for the others.
2. **Pay:** find the economic incidence of each part (your incidence call).
3. **Path:** total the primary balance, then project debt in a normal and a stressed case (your budget stress test).
4. **Trap:** find the binding constraint and test failure, instrument and conditions (your growth diagnosis).
5. **Call:** give a verdict, a confidence grade and a reversal condition.

| Confidence | Use it when |
| --- | --- |
| **High** | The verdict holds across every plausible value of the uncertain inputs |
| **Medium** | One plausible change in one input would flip it |
| **Low** | A key input could easily fall on either side, or several inputs could flip the verdict |

A **reversal condition** must be checkable. "Things might change" fails. "Flips if growth reaches the interest rate" passes.

#### Worked example: the Republic of Altavia (invented)

**The facts** (money in crowns, per year):

- GDP is 1,000 billion, debt is 600 billion, the primary balance is zero, $r = 6\%$, $g = 4\%$.
- **Tax:** a 4% wage levy, legally paid by employers, raising 15 billion after behaviour changes. Elasticity of labour supply is 0.2; of employers' demand for labour, 0.6.
- **Tariff:** 60% on imported van battery packs. Imports nearly stop, and it collects 1.6 billion.
- **Subsidy:** 200,000 on every pack bought. Before it, 80,000 packs sell at 1,000,000 each. Buyers' demand elasticity is 0.75. Supply elasticity is 0.25 behind the tariff and would be 3 with open imports.
- **Borrowing:** a state bank borrows 60 billion in foreign currency, with a government guarantee, to build battery factories. It is left out of the budget.
- **Plan terms:** no export target and no end date. Firms name power cuts as their worst obstacle.

#### Move 1: Link

```mermaid
flowchart TD
    T["Battery tariff"] --> S["Imports stop, supply responds weakly"]
    S --> C["Subsidy mostly raises sellers' price"]
    C --> P["Primary balance"]
    T --> P
    L["Wage levy"] --> P
    L --> W["Lower pay over time"]
    T --> X["Exporters pay more for batteries"]
    X --> G["Slower growth g"]
    P --> D["Debt ratio"]
    G --> D
    H["Guaranteed foreign loan"] -.->|"if called"| D
    D --> R["Lenders may raise r"]
    R --> D
```

#### Move 2: Pay

**Levy.** The side that responds *less* bears *more*.

$$
\text{workers' share}=\frac{0.6}{0.2+0.6}=75\%
$$

Workers bear about 11 of the 15 billion, mostly as slower pay growth. *Why not employers?* Workers cannot easily reduce their work, while employers can more readily reduce hiring. In the short run, with pay fixed by contracts, employers bear more.

**Subsidy, behind the tariff.** For a subsidy, the less responsive side *gains* more.

$$
\text{buyers' share}=\frac{0.25}{0.25+0.75}=25\%
$$

Buyers' price falls by only 50,000 (5%), and sellers receive 150,000 more. Sales rise $0.75 \times 5\% = 3.75\%$, or 3,000 packs. The bill is $83{,}000 \times 200{,}000 = 16.6$ billion.

$$
\text{cost per extra pack}=\frac{16.6\text{ billion}}{3{,}000}\approx 5.5\text{ million}
$$

That is 5.5 times the price of a pack.

**The interaction.** With open imports, and the same starting point for comparison, buyers would get $3/3.75 = 80\%$. Sales would rise 12%, and each extra pack would cost about 1.9 million. **The tariff turns a mostly-buyer subsidy into a mostly-seller one.**

**Tariff.** Van makers and their customers pay more than they would with open imports. [Inference] Overall, wage earners fund much of a transfer to battery sellers, which is hard to defend on fairness.

#### Move 3: Path

The recurring budget effect is $15 + 1.6 - 16.6 = 0$. The primary balance that would hold debt steady is:

$$
0.60 \times \frac{0.06-0.04}{1.04}\approx 1.15\%\text{ of GDP}
$$

Altavia has zero, so debt drifts up.

Now stress it. These are **assumptions**, chosen to be harsh: dearer inputs cut $g$ to 3%, worried lenders lift $r$ to 8%, and in year 3 the guarantee is called. A weaker currency makes that bill about 66 billion, or 6% of GDP.

| Debt, % of GDP | Now | Yr 1 | Yr 2 | Yr 3 | Yr 4 | Yr 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Normal case | 60.0 | 61.2 | 62.3 | 63.5 | 64.7 | 66.0 |
| Stressed case | 60.0 | 62.9 | 66.0 | 75.2 | 78.8 | 82.6 |

*Why show both?* The first tests the government's own assumptions. The second tests what its own package could do to them. Under stress, holding debt at 60% would need a surplus of about 2.9% of GDP.

#### Move 4: Trap

| Test | Finding |
| --- | --- |
| Binding constraint | Evidence points to power cuts, which the plan leaves alone |
| Failure claimed | Learning-by-doing that spills over to other firms |
| Instrument | Tariff and purchase subsidy reward selling at home, not learning |
| Conditions | No export test and no exit, so firms can expect rescue and lobby for renewal |

The danger is a protected, high-cost industry that keeps drawing public money while growth stalls.

#### Move 5: Call

| Claim | Verdict | Confidence | Reverses if |
| --- | --- | --- | --- |
| "Employers pay" | Workers bear most in the long run | Medium | Demand for labour is less elastic than supply (below 0.2) |
| "Subsidy helps buyers" | Sellers gain most | Medium | Supply elasticity exceeds 0.75, for example if imports reopen |
| "Plan builds industry" | Fails the design test | High, as written | It gains proven spillovers, export tests, a dated exit and a fix for power |
| "Debt is safe" | Ratio rises | High while $r > g$ | $g$ reaches $r$ with no guarantee call, or the surplus reaches the steadying level |

**Overall: reject as written, with high confidence.** Two individual findings are only medium, yet the overall call is high. Even if both flipped in the government's favour, the debt drift and the weak plan design would remain. **A sound verdict need not be certain about everything.**

Note that one reversal is not automatically approval. Buyers getting most of a subsidy still does not show that the extra packs are worth 1.9 million each in public money.

---

### Faded Example

**Brisca (invented).** GDP is 200 billion and debt is 260 billion (130%). The primary balance is zero, $r = 5\%$ and $g = 2\%$.

The government proposes:

- cutting 4 billion of public investment in ports and power lines;
- a high tariff on power cable, to protect the only local maker, which cannot expand quickly.

The multiplier on this investment is estimated at 1.5. Each 1 billion of lost GDP loses 0.4 billion of revenue. World cable sellers can easily sell elsewhere, and the public grid company has few substitutes for cable.

The ministry says: "The cut takes 4 billion off debt, and foreign sellers will pay the tariff."

**Step 1: Link (done for you).** The cut lowers GDP, which lowers revenue. The tariff raises cable costs, so the remaining grid money buys less.

> [!question] Step 2: Path  
> Find next year's debt ratio **without** the cut, then **with** it.

> [!check]- Answer & Why  
> **Without:** debt is $260 \times 1.05 = 273$ and GDP is $200 \times 1.02 = 204$, so the ratio is **133.8%**.
>
> **With:** GDP falls by $1.5 \times 4 = 6$, to 198. Revenue falls by $0.4 \times 6 = 2.4$, so the net saving is only $4 - 2.4 = 1.6$. Debt is 271.4, and the ratio is **137.1%**.
>
> Debt in crowns falls, but GDP falls proportionally more. The ratio goes **up**.

> [!question] Step 3: Pay  
> Who bears the cable tariff?

> [!check]- Answer & Why  
> Mostly **domestic buyers**. Foreign supply is very elastic (sellers can go elsewhere) and demand is inelastic, so nearly the whole tariff passes into the price. The grid company pays first, then electricity users or taxpayers. The local maker gains from the higher price.

> [!question] Step 4: Call  
> Give a verdict on the cut, with a confidence grade and a reversal condition. Test a multiplier of 0.5. Then, if you can, find the break-even multiplier.

> [!check]- Answer & Why  
> At 0.5, GDP is 202, the revenue loss is 0.8 and debt is 269.8. The ratio is 133.6%, just **below** 133.8%.
>
> For break-even, with multiplier $m$:
>
> $$
> \frac{269+1.6m}{204-4m}=\frac{273}{204}\quad\Rightarrow\quad m\approx 0.58
> $$
>
> **Verdict:** the cut raises the ratio in year one. **Confidence: medium**, because the result depends on the multiplier estimate. **Reverses if** the multiplier is below about 0.58.
>
> This is a first-year result. A lasting saving could lower the ratio later if GDP recovers, but cutting useful ports and power lines could also lower long-run $g$. The tariff makes that risk worse.

---

### Boundary Conditions & Failure Modes

| Where the routine can break | What to do |
| --- | --- |
| Elasticities or the multiplier are unknown | Run a low and a high value. If the verdict flips, lower your confidence |
| Short run and long run disagree | Give both and name the period |
| A few sellers or buyers dominate the market | Do not rely on the share formula, since pass-through can differ widely, even above 100% |
| Large price changes | Treat elasticity results as approximations |
| $r$ and $g$ are treated as fixed | Ask what the package itself does to them |

**Two overcorrections to avoid.**

- Spending cuts do not *always* raise the debt ratio. Brisca with a multiplier of 0.5 shows a fall.
- Protection does not *always* fail. It needs the same design test each time.

#### The politics check

A good condition on paper may never be enforced.

- **Who must act to stop it?** A subsidy that continues automatically survives deadlock. One needing a yearly *appropriation* (a vote releasing the money) gets reviewed, though lobbying can still renew it.
- **Who notices?** Battery sellers gain a lot each and will organise. Workers each lose a little and may not.
- **What is hidden?** A guarantee left out of the budget can grow without a vote on its cost.

So write reversal conditions that someone independent can check, with a stated consequence: "If exports miss the target in year 3, support ends unless lawmakers vote to renew it."

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: Corvan  
> GDP is 500 billion, debt is 400 billion, the primary balance is zero, $r = 7\%$ and $g = 5\%$. The dossier:
>
> - A land tax raising 5 billion a year, legally paid by **tenants**. The supply of land is fixed.
> - A home-buyer grant costing 8 billion a year, where planning rules block new building.
> - A steel tariff raising 1 billion, with no end date or export test. Car exporters use the steel. The government also guarantees 25 billion of the steelmaker's debt.
> - A one-off 10 billion of borrowing for flood defences. Their benefit is estimated at 14 to 25 billion in today's money. Each crown of public money costs society 1.25.
>
> Apply all five moves. Include next year's debt ratio, with and without a guarantee call.

> [!check]- Answer & Why  
> **Link:** the tariff raises exporters' costs, which can slow growth. The guarantee puts steel's risk on the budget. The grant adds to borrowing alongside the flood works.
>
> **Pay:**
>
> - Land tax: **owners** bear it, since land cannot be withdrawn. Who sends the money does not decide this. Land prices fall as the future tax is capitalised.
> - Grant: **sellers** capture most of it through higher house prices.
> - Tariff: car makers and their customers or workers pay.
>
> **Path:**
>
> - Year-one primary balance: $5 + 1 - 8 - 10 = -12$ billion.
> - Debt: $400 \times 1.07 + 12 = 440$. GDP: 525. Ratio: **83.8%**.
> - With the guarantee called: $465/525 =$ **88.6%**.
> - Holding 80% needs debt of 420, which means a primary **surplus of 8 billion**.
>
> **Trap:** the steel support has no export test or exit, and the guarantee invites rescue. Retaliation against exports is a further risk.
>
> **Flood defences:** these are a public good. Protection for one household does not reduce it for another, and non-payers cannot easily be left out, so private provision falls short. The cost is $10 \times 1.25 = 12.5$, below even the low benefit estimate of 14.
>
| Part | Call | Confidence | Reverses if |
| --- | --- | --- | --- |
| Land tax | Keep | High on owners bearing it | It also taxes buildings, whose supply can shrink over time |
| Grant | Reject | Medium to high | New building becomes responsive enough for buyers to gain, and cost per extra home passes a benefit test |
| Steel package | Reject | High, as written | Proven failure, fitting tool, export test and exit |
| Flood works | Approve | High within the stated range | Benefits fall below 12.5 billion |
>
> **What is left over:** dropping the grant and tariff leaves a recurring surplus of $+5$ billion. That is still short of what is needed. In year two, debt is $440 \times 1.07 - 5 = 465.8$ on GDP of 551.25, or **84.5%**. The revised package is better but **not yet enough** to stop the rise.

> [!question] Transfer: a city, not a country  
> Port Ellery is losing 2% of its residents a year. It proposes a sharp rise in its local business tax to repay stadium bonds, calling the stadium a growth plan. Firms can move to a neighbouring town ten minutes away. The city cannot create its own money. Give your call, confidence and reversal condition.

> [!check]- Answer & Why  
> **Link and Pay:** the tax pushes movable firms out. Over time, more of the burden falls on what cannot easily leave: landowners through lower property values, and residents tied to the area.
>
> **Path:** the city's tax base matters more than national GDP here. Fixed bond payments on a shrinking base can start a spiral of higher rates, more departures and less revenue, the pattern to watch for after Detroit.
>
> **Trap:** nothing shows that lack of a stadium is the binding constraint.
>
> **Call:** reject. **Confidence: medium to high** on the risk, low on its exact size.
>
> **Reverses if** evidence shows firms are unlikely to move *and* the stadium brings in enough *new* revenue, beyond spending merely shifted from elsewhere in the city, to cover the bonds.

---

### Retention Anchors

**Five moves:** Link → Pay → Path → Trap → Call.

**Decision triggers**

| When you hear | Check |
| --- | --- |
| "Firms will pay" | Who can least easily change behaviour? |
| "The subsidy helps buyers" | How easily can supply expand? |
| "It is fully funded" | Is the primary balance enough, given $r$ and $g$? |
| "Cuts will lower debt" | What happens to GDP and revenue? |
| "Protection will build industry" | What failure, what tool, what test, what exit? |
| "It costs the budget nothing" | What has been guaranteed? |

**Invariants**

- The law names who remits a tax. Markets decide who bears it.
- With a positive debt and no debt jumps, a zero primary balance and $r > g$ means a rising ratio.
- A change in one part can change another part's verdict.

**Error traps**

- Adding up separate verdicts without drawing the links.
- Treating more output as proof of national gain.
- Refusing to judge because something is uncertain.
- Claiming certainty without saying what would change your mind.

The finished answer to any dossier sounds like this: **"Here is my call, how sure I am, and what would change it."**
