## Compared to What?

### Advance Organizer

This is the last kind of tool you need before judging policy: a way to say what a choice **changed**. Tax proposals, budgets, subsidies and industrial plans all arrive with claims such as "it worked", "it failed" or "we've invested too much to stop". Each one hides a comparison, and your job is to find it.

You will learn three ideas:

- **Counterfactual baseline:** what would have happened without the choice. *Counterfactual* means "contrary to what actually happened".
- **Opportunity cost:** the value of the best alternative you give up.
- **One-more-unit (marginal) reasoning:** judging the next step by what it alone adds and costs. *Marginal* means "the next one".

**Refresher:** in *Who Buys, Who Sells, and at What Price*, the market-clearing price was where the quantity buyers want equals the quantity sellers offer, with buyers weighing willingness to pay and sellers weighing cost.

> [!question] Entry Prediction  
> City A starts taxing sugary drinks. Yearly sales fall from 1,000,000 litres to 920,000.
>
> City B is nearby and similar, with no tax. Its sales fall from 500,000 litres to 470,000.
>
> A's mayor says, "The tax removed 80,000 litres." What is your estimate? Commit to a number before opening.

> [!check]- Answer & Why  
> **About 20,000 litres.**
>
> B fell by $30{,}000 / 500{,}000 = 6\%$ with no tax. If A would also have fallen 6%, A would have sold $1{,}000{,}000 \times 0.94 = 940{,}000$ litres without the tax.
>
> It actually sold 920,000, so the tax accounts for $940{,}000 - 920{,}000 = 20{,}000$. The other 60,000 would have disappeared anyway.
>
> The answer depends on B being a fair stand-in for "A without the tax". We test that assumption below.

---

### Intuition to Formalism (Concreteness Fading)

#### Scene 1: The "free" empty lot

A town owns an empty lot and can use it for **one** thing. Suppose building costs are the same for all three options, and these figures show what residents would be willing to pay for each.

| Use of the lot | Value to residents |
| --- | --- |
| Clinic | $9 million |
| Parking | $6 million |
| Park | $4 million |

Choosing the clinic means giving up the parking or the park, but never both, because the lot could only have held one of them. The **opportunity cost** of the clinic is the best one given up: parking, worth $6 million.

The town paid nothing for the lot this year, yet using it is not free. "Free" would mean that nothing else could have been done with it.

This also explains a seller's *cost* from the last unit. A farmer's cost of growing rice includes what the same land and time would have earned growing corn.

#### Scene 2: How many night buses?

The town can run up to five night buses. Each costs $400 a week.

| Bus | Extra benefit per week | Extra cost | Extra gain | Total gain |
| --- | --- | --- | --- | --- |
| 1st | $900 | $400 | +$500 | $500 |
| 2nd | $700 | $400 | +$300 | $800 |
| 3rd | $500 | $400 | +$100 | **$900** |
| 4th | $300 | $400 | −$100 | $800 |
| 5th | $100 | $400 | −$300 | $500 |

Run **three**. All five together still show a gain ($2,500 of benefit against $2,000 of cost), and the *average* bus brings $500. Both facts hide that the fourth and fifth buses each lose money for the town's residents.

The question is rarely "Is this programme good?" It is usually "Is the **next** piece of it worth more than it costs?"

#### Scene 3: Two paths through the same year

Now return to the drinks tax. Only one path happened. The other has to be estimated.

**Actual sales against the no-tax baseline (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 360" role="img" style="max-width:100%;height:auto" font-family="sans-serif" font-size="13">  
<title>Actual sales against the no-tax baseline (svg_diagram)</title>  
<line x1="70" y1="30" x2="70" y2="320" stroke="currentColor" stroke-width="1" />  
<line x1="70" y1="320" x2="460" y2="320" stroke="currentColor" stroke-width="1" />  
<text x="120" y="340" text-anchor="middle" fill="currentColor">Last year</text>  
<text x="440" y="340" text-anchor="middle" fill="currentColor">This year</text>  
<text x="62" y="64" text-anchor="end" fill="currentColor">1,000k</text>  
<text x="62" y="244" text-anchor="end" fill="currentColor">940k</text>  
<text x="62" y="304" text-anchor="end" fill="currentColor">920k</text>  
<text x="78" y="22" fill="currentColor">Litres sold (axis does not start at zero)</text>  
<line x1="120" y1="60" x2="440" y2="240" stroke="`#888888`" stroke-width="3" stroke-dasharray="8 6" />  
<line x1="120" y1="60" x2="440" y2="300" stroke="`#2f80ed`" stroke-width="3" />  
<circle cx="120" cy="60" r="5" fill="`#2f80ed`" />  
<circle cx="440" cy="240" r="5" fill="`#888888`" />  
<circle cx="440" cy="300" r="5" fill="`#2f80ed`" />  
<text x="280" y="135" fill="currentColor">Without tax (estimated)</text>  
<text x="170" y="220" fill="`#2f80ed`">With tax (actual)</text>  
<path d="M470 60 h10 v180 h-10" fill="none" stroke="`#888888`" stroke-width="2" />  
<text x="488" y="150" fill="currentColor">−60k anyway</text>  
<path d="M470 242 h10 v58 h-10" fill="none" stroke="`#e8590c`" stroke-width="3" />  
<text x="488" y="276" fill="`#e8590c`">−20k tax</text>  
<path d="M590 60 h10 v240 h-10" fill="none" stroke="currentColor" stroke-width="2" />  
<text x="608" y="175" fill="currentColor">−80k total</text>  
<text x="608" y="193" fill="currentColor">before/after</text>  
</svg>

- **Before-and-after** compares this year's actual with last year's actual: −80,000.
- **With-and-without** compares this year's actual with this year's *baseline*: −20,000.

#### The abstract rule

All three scenes subtract one world from another:

$$
\text{Effect of a choice} = \text{outcome with it} - \text{outcome without it, at the same time}
$$

| Idea | "With" world | "Without" world |
| --- | --- | --- |
| Counterfactual baseline | The policy happens | The policy does not happen |
| Opportunity cost | Resources used this way | Resources in their best other use |
| Marginal reasoning | One more unit | Stop here |

---

### Worked Example: A Factory Grant

A government pays a factory $5,000,000, and the factory hires 200 people. The minister says each job cost $25,000. Records and similar factories suggest it would have hired 150 without the grant.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Set the baseline | 150 jobs | Credit needs a "without" world. |
| 2. Find the change caused | $200 - 150 = 50$ jobs | Only the difference belongs to the grant. |
| 3. Cost per **extra** job | $\$5{,}000{,}000 / 50 = \$100{,}000$ | The money bought 50 jobs, not 200. |
| 4. Name what was given up | For example, 100 nurses for a year at $50,000 each | The same money had other uses. |
| 5. Check the next unit | A second $5,000,000 adds only 20 jobs: $250,000 each | The first grant's result does not justify the second. |

This does **not** yet say the grant was bad. It tells you the real price of what was bought, so you can compare it with the alternative.

#### Your turn: the faded example

> [!question] Solar panel grants  
> A government gives $2,000 to every household that buys a solar panel. 1,000 households claim it, and 700 of them would have bought anyway.
>
> 1. Extra buyers = ______
> 2. Total spending = ______
> 3. Spending per extra buyer = ______
>
> Then: raising the grant to $3,000 would attract 100 more buyers, and every buyer would receive $3,000. What does **each of those 100** cost the government?

> [!check]- Answer & Why
>
> 1. $1{,}000 - 700 = 300$ extra buyers.
> 2. $1{,}000 \times \$2{,}000 = \$2{,}000{,}000$.
> 3. $\$2{,}000{,}000 / 300 \approx \$6{,}667$.
>
> **The raise:** new spending is $1{,}100 \times \$3{,}000 = \$3{,}300{,}000$. That is $1,300,000 more, for 100 more buyers, or **$13,000 each**.
>
> **Why so high?** The extra $1,000 also goes to all 1,000 households who were already buying. Marginal reasoning counts every cost the next step triggers, not just the payment to the newcomer.

---

### First-Principles Mechanism & Misconceptions

#### Why subtraction works

A choice can only be responsible for what **differs** because of it. Anything that happens in both worlds cancels when you subtract.

Write $A_{\text{last}}$ and $A_{\text{now}}$ for actual outcomes, and $B_{\text{now}}$ for the baseline. Then:

$$
\underbrace{A_{\text{now}} - A_{\text{last}}}_{\text{before-and-after}} = \underbrace{(A_{\text{now}} - B_{\text{now}})}_{\text{effect of policy}} + \underbrace{(B_{\text{now}} - A_{\text{last}})}_{\text{would have happened anyway}}
$$

Plug in the drinks numbers, in thousands: $-80 = (-20) + (-60)$. Before-and-after equals the true effect **only if** the second term is zero.

```mermaid
flowchart TD
    A["Claim: the policy did this"] --> B["What would have happened without it?"]
    B --> C["Find a stand-in: similar place, group or forecast"]
    C --> D{"Did both move alike before the policy?"}
    D -- "No" --> E["Weak baseline: find another"]
    D -- "Yes" --> F{"Did something else, or the policy itself, disturb the stand-in?"}
    F -- "Yes" --> E
    F -- "No" --> G["Effect = actual minus baseline"]
    G --> H["Compare with the best other use of the resources"]
```

**Boundary condition:** suppose City A's residents drive to City B for untaxed drinks. Then B is no longer "a world without the tax", because the tax changed B's sales too. A's shop sales also stop measuring how much A's residents drink.

#### Misconception 1: "It happened afterwards, so the policy caused it"

> [!question] Predict  
> *Austerity* means cutting spending or raising taxes to reduce borrowing. Greece did this severely after 2009, and its debt as a share of GDP then rose sharply.
>
> Does that prove austerity raised the debt share?

> [!check]- Answer & Why  
> **No. The rise alone proves neither that the cuts raised it nor that they failed to lower it.** You need the baseline.

**Refute.** The record is striking. Stripping out interest and the effects of the slump itself, Greece's budget went from a deficit of 13.6% of GDP in 2009 to a surplus of 5.8% in 2013. Yet its debt ratio rose 45.3 points, to 175% of GDP. That is before-and-after evidence. [lse](https://www.lse.ac.uk/asset-library/hellenic-observatory/greese-no87.pdf)

**Repair.** One research team used an economic model to build the missing world. It concluded that austerity was contractionary enough to push up debt-to-GDP ratios in high-debt economies. *Contractionary* means it shrank total output. This is a model-based estimate, so its baseline is only as good as the model. [cepr](https://cepr.org/article/austerity-aftermath-great-recession)

The baseline also needs to be **possible**. Greece turned to bailout loans from euro-area countries and others in May 2010. "Keep borrowing as before" was therefore not a realistic alternative. A fair comparison names what else was actually available, such as different loan terms, slower cuts or failing to repay. [lse](https://www.lse.ac.uk/asset-library/hellenic-observatory/greese-no75.pdf)

**How a cut can raise a ratio (made-up numbers):** without cuts, debt is 140 and GDP is 100, giving 140%. With cuts, debt is only 136, but GDP is 92, giving about 148%. Less debt, yet a higher share, because the total underneath shrank more. This can happen; it does not have to.

#### Misconception 2: "We've spent too much to stop now"

Money already spent, which no choice can recover, is called a **sunk cost**.

Harrisburg, Pennsylvania had a trash-burning plant that was deeply in debt. City leaders saw selling more bonds to rebuild and enlarge it as the only way out. A *bond* is a tradable IOU. The contractor later left the work unfinished and went bankrupt. By 2013, the city was near bankruptcy, largely because of about $260 million of debt it had guaranteed for upgrades and repairs to the plant. [NPR](https://www.npr.org/transcripts/127865023)[sec](https://www.sec.gov/news/press/2013/2013-82.htm)

> [!question] Predict  
> Use simplified, made-up numbers. A city already owes $100 million on a plant. A rebuild costs $120 million today and would bring in $90 million of extra income, measured in present value. Closing costs and brings in nothing further.
>
> A councillor says, "Without the rebuild, the first $100 million is wasted." Rebuild or close?

> [!check]- Answer & Why  
> **Close.**
>
|  | Old debt | New cost | New income | Net position |
| --- | --- | --- | --- | --- |
| Close | −100 | 0 | 0 | **−100** |
| Rebuild | −100 | −120 | +90 | **−130** |
>
> The old $100 million appears in **both rows**, so it cancels. The rebuild loses $30 million on its own terms. Trying to rescue the old money adds a new loss.

**Repair.** Ask only: from today, what differs between continuing and stopping? Old debt **still has to be paid**. It is simply not a reason to prefer one option.

**Boundary:** past spending can matter when it changes the future. A half-built bridge may be cheap to finish, and a machine may have resale value. Count those future amounts, not the past bill.

**What the Harrisburg facts do not show:** the debt and the failed rebuild do not reveal exactly how officials calculated. [Inference] A plan presented as the way out of old debt carries a sunk-cost risk, and should be tested on its new costs and new income.

---

### Contrasting Cases

Two countries tried to build up industries. Look for the comparison each judgment uses.

**South Korea, heavy and chemical industries, 1973–1979.** Economist Nathan Lane compared targeted industries with untargeted ones, year by year, before and after the policy began. He found that targeted industries' output grew by over 100% relative to the others, and that benefits lasted after the policy ended. The main tool was government-steered lending, with trade protection playing a smaller part. [Manufacturing Revolutions: Industrial Policy and Industrialization in South Korea +2](https://arxiv.org/pdf/2505.20566)

**Brazil, protected microcomputers, up to 1990.** Luzio and Greenstein found rapid progress, but slower than international competition could have delivered. Brazil's best machines for the price trailed world markets by three to five years. [kellogg.northwestern.edu](https://www.kellogg.northwestern.edu/faculty/research/detail/1995/measuring-the-performance-of-a-protected-infant-industry-the)

|  | Korea case | Brazil case | Non-example |
| --- | --- | --- | --- |
| Claim | Targeted industries gained | Protected computers lagged | "Output rose, so protection worked" |
| Comparison | Targeted against untargeted industries | Brazilian against world machines | This year against earlier years |
| What it can show | Extra growth linked to the policy | A gap from what buyers might have had | Only that output changed |
| What to watch | The policy may also affect untargeted industries | World markets are an imperfect "Brazil without protection" | No baseline at all |

Neither case shows that protection **always** works or always fails. In Brazil, "computers improved quickly" was true and still did not settle the question. Korea's result concerns one package of policies in one period, not tariffs in general.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Why do a sunk cost and a background trend drop out of a good comparison? Give one reason that covers both.

> [!check]- Answer & Why  
> Each is present **with and without** the choice, so subtracting one world from the other removes it. A choice cannot be credited with, blamed for or improved by something it does not change.

> [!question] 2. Discrimination  
> Which claim is a with-and-without comparison?
>
> A. "Unemployment fell from 9% to 7% after the training scheme."  
> B. "Unemployment fell 2 points in regions with the scheme and 2 points in similar regions without it."  
> C. "We have spent three years on the scheme, so it deserves a fourth."

> [!check]- Answer & Why  
> **B.** It has a stand-in for the missing world, and it suggests the scheme added roughly nothing to the fall in regional unemployment.
>
> A is before-and-after only. C uses past spending, not what a fourth year would add.
>
> B is still not proof. The regions need to have been moving alike beforehand, and nothing else should have disturbed one of them.

> [!question] 3. Novel transfer  
> A country protects phone assembly. Yearly output rises from 50 million phones to 80 million. Comparable unprotected industries grew 40% over the same period.
>
> (a) Estimate the policy's effect on output.  
> (b) Name two more things you need before calling the policy worthwhile.

> [!check]- Answer & Why  
> **(a)** The baseline is $50 \times 1.4 = 70$ million, so the estimated effect is $80 - 70 = 10$ million phones, not 30 million. This assumes phone assembly would have grown like the comparison industries.
>
> **(b)** Any two of these:
>
> - Opportunity cost: what the money, workers and higher prices paid by buyers could otherwise have achieved.
> - Marginal reasoning: whether one more year of protection adds more than it costs.
> - A world comparison: whether price and quality are closing the gap with foreign producers, or whether output survives only while protected.
>
> More output does not by itself mean a competitive industry.

> [!question] 4. Spiral link: who buys, who sells, at what price  
> Region X gives farmers fertiliser vouchers. Its rice price falls from $40 to $34 a sack. Region Y has the same good weather and no vouchers, and its price falls from $40 to $36. The two regions do not trade rice.
>
> What did the vouchers do to the price? Explain using supply.

> [!check]- Answer & Why  
> **About $2 of the $6 fall.**
>
> Good weather shifts supply to the right in both regions: farmers offer more at every price, so the market-clearing price falls. Y suggests X would have reached $36 without vouchers. Vouchers lower farmers' costs, shifting X's supply further right and taking the price to $34.
>
> The other $4 would have happened anyway. The no-trade condition matters because trade could let X's vouchers move Y's price, spoiling the baseline.

---

### Retention Anchors

**Primitives**

- **Counterfactual baseline:** the outcome without the choice, at the same time.
- **Opportunity cost:** the value of the best alternative given up.
- **Marginal reasoning:** extra benefit against all extra cost of the next step.
- **Sunk cost:** spent, unrecoverable and the same whatever you choose.

**Causal edges**

- Actual − baseline → estimated effect.
- Before-and-after = policy effect + what would have happened anyway.
- Policy disturbs the comparison group → baseline is contaminated.
- Output falls faster than debt → debt-to-GDP ratio rises.

**Refuted**

- ✗ "It came afterwards, so the policy caused it." → Ask what would have happened without it.
- ✗ "We've spent too much to stop." → Compare only what differs from today.

**The one question to carry forward:** *Compared to what?* The next chapter uses it to ask who really pays a tax, which may differ from whom the law names.
