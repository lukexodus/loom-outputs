## Two Consolidations: Canada and Greece

### Advance Organizer

You can already project a debt ratio from interest, growth and the primary balance. This chapter asks what happens when a government **acts** to change that path, and who carries the cost.

The first new idea is **fiscal consolidation**: a deliberate set of tax rises, spending cuts or both, meant to improve the primary balance (revenue minus non-interest spending). "Austerity" is the everyday name for it.

The problem this unit solves is that two governments can both consolidate and see their debt ratios move in opposite directions. You need to be able to say why.

**Refresher.** The debt law of motion links this year's debt ratio to last year's, the interest rate, GDP growth and the primary balance. "Compared to what?" means a policy's effect is the gap between what happened and what would have happened without it.

> [!question] Entry Prediction  
> In 2009 Greece's government debt was about 127% of GDP. Over the next four years it raised taxes and cut spending heavily. In 2012 private lenders also agreed to cancel a large slice of what they were owed.
>
> By the end of 2013, was the debt ratio **much lower**, **about the same** or **much higher**? Commit to an answer, with one reason.

> [!check]- Answer & Why  
> **Much higher:** about 178% of GDP in 2013, up from 127% in 2009.  
> [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)  
> If you said "lower", you probably tracked only the top of the ratio (debt) and the direct effect of the cuts. The bottom of the ratio, GDP, was shrinking at the same time. The rest of this unit separates these moving parts.

---

### Intuition to Formalism

#### Concrete: two invented countries

Northland and Southland each start with debt of 100% of GDP and a primary balance of −3% of GDP. Each passes the same package, designed to turn that into a **surplus of +2%**.

- **Northland's** neighbours are booming and buy more of its exports. Its GDP (in money terms) grows 5%, and it pays 5% interest.
- **Southland's** neighbours are in a slump and lenders are nervous. Its GDP shrinks 6%, and it pays 6% interest. Because incomes fall, tax receipts drop and support spending rises, so its primary balance ends at **−1%**, not the planned +2%.

These names give the other two new ideas:

- **External tailwinds and headwinds** are forces outside the budget package that help or hurt while it takes effect. The main ones here are foreign demand for your exports, the cost of borrowing and the exchange rate.
- **Recession feedback** is the route by which consolidation shrinks the economy, and that shrinkage then works against the budget and the debt ratio.

#### Representational: the causal map

```mermaid
flowchart LR
    C["Consolidation: tax rises, spending cuts"] -->|"direct: improves"| P["Primary balance"]
    C -->|"weakens demand"| Y["GDP"]
    Y -->|"if GDP falls: less tax, more support"| P
    P -->|"surplus lowers, deficit raises"| D["Debt / GDP"]
    Y -->|"smaller GDP raises ratio"| D
    X["Export demand and currency"] -->|"tailwind or headwind"| Y
    R["Borrowing costs"] -->|"higher cost raises"| D
    R -->|"affects demand"| Y
    W["Debt write-down"] -->|"removes debt directly"| D
```

The package pushes the ratio **down** through the direct arrow and **up** through the GDP arrows. The outcome depends on the sizes of both and on the outside forces.

#### Abstract: the rule

$$
d_t = d_{t-1}\times\frac{1+r_t}{1+g_t} - p_t + j_t
$$

| Symbol | Meaning | What can move it |
| --- | --- | --- |
| $d_t$ | debt ÷ GDP this year | the result |
| $r_t$ | interest rate on the debt | lenders, central bank |
| $g_t$ | GDP growth in money terms | slump or boom, exports, prices |
| $p_t$ | primary surplus ÷ GDP (negative means deficit) | the package **and** the economy |
| $j_t$ | debt jumps outside the deficit | bank rescues (+), write-downs (−) |

**The invariant:** consolidation is judged by what it does to $p$, $g$ and $r$ *together*, compared with a no-consolidation path. A write-down sits in $j$. It is not a budget cut.

#### Worked example: Northland and Southland

**Step 1, Northland.** Use $d_{t-1}=100$, $r=0.05$, $g=0.05$, $p=2$ and $j=0$.

$$
d_t = 100 \times \frac{1.05}{1.05} - 2 = 98
$$

*Why it falls:* growth exactly offsets interest, so the whole surplus reduces the ratio.

**Step 2, Southland.** Use $r=0.06$, $g=-0.06$ and $p=-1$.

$$
d_t = 100 \times \frac{1.06}{0.94} + 1 \approx 113.8
$$

*Why it rises:* interest enlarges the top while the slump shrinks the bottom, adding about 12.8 points. The remaining deficit adds 1 more.

**Step 3, compare with no package.** Suppose that without it Southland's GDP would have shrunk only 1%, with a deficit of 3% and the same interest rate:

$$
100 \times \frac{1.06}{0.99} + 3 \approx 110.1
$$

*Why this matters:* under these assumed numbers, the package left the ratio higher than doing nothing. That verdict depends on the no-package path being possible. If no one would lend Southland the money for a 3% deficit, that path does not exist.

> [!question] Faded example  
> Eastland has $d_{t-1}=80$, $r=4\%$ and $g=-2\%$. It planned a surplus, but the slump left a **deficit** of 2% of GDP. Lenders then cancelled debt worth 10% of GDP.
>
> 1. Find $d_t$.
> 2. Find $d_t$ without the cancellation.
> 3. Did the falling ratio show that the budget package worked?

> [!check]- Answer & Why
>
> 1. $80 \times \frac{1.04}{0.98} + 2 - 10 \approx 76.9$
> 2. $80 \times \frac{1.04}{0.98} + 2 \approx 86.9$
> 3. **No.** The ratio fell from 80 to 76.9 only because of the $j$ term. Without it, the ratio rose by about 7 points. Crediting the budget for a write-down mixes up two different actions. To judge the package itself, you would still need the no-package path.

---

### First-Principles Mechanism & Misconceptions

#### Why consolidation can fight itself

A government's spending is someone's income, and a tax rise reduces what someone has left. When the government consolidates, demand for goods and labour can fall. That produces two effects:

1. **The budget effect:** a smaller tax base brings in less revenue, and more people need support. The primary balance improves by less than the package's face value.
2. **The ratio effect:** GDP is the bottom of debt ÷ GDP. If it shrinks, the ratio rises even with no new borrowing.

Tailwinds work against this. Foreign buyers can replace some of the lost domestic demand. Lower interest rates reduce $r$ and encourage private spending. A **depreciation** (a fall in the currency's price) makes your exports cheaper to foreigners.

#### Boundary conditions

- **Not every slump is recession feedback.** A banking crisis or a collapse in lending can shrink GDP with no budget cut at all.
- **Your own currency is no guarantee.** A cheaper currency helps only if foreigners can and will buy more. If your debt is in foreign currency, depreciation also raises the debt.
- **The next question is size.** How far GDP moves for a given cut is the subject of the next unit. Here, GDP paths are either observed or assumed.

> [!question] Misconception 1: "Austerity always shrinks debt-to-GDP"  
> The argument runs: less borrowing means less debt, so the ratio must fall. **Predict** which link breaks.

> [!check]- Answer & Why  
> **Refute:** Greece's ratio rose sharply during a very large consolidation.
>
> **Why the argument tempts:** it is right about the direct effect. A smaller deficit does mean less new borrowing than otherwise.
>
> **Repair:** slower growth of debt is not the same as a falling *ratio*. If GDP shrinks, the bottom falls. A deficit that is smaller but still positive also keeps adding to the top.

> [!question] Misconception 2: "Austerity can never bring the ratio down"  
> Someone who has studied Greece concludes that cuts always backfire. **Predict** what kind of case would refute this.

> [!check]- Answer & Why  
> **Refute:** Canada consolidated in the mid-1990s and its ratio fell.
>
> **Why the claim tempts:** recession feedback is real, and Greece is a vivid example.
>
> **Repair:** feedback is one force among several. Where growth holds up and borrowing costs fall, the direct improvement in the primary balance can lower the ratio. One Greece cannot establish "never", just as one Canada cannot establish "always".

---

### Contrasting Cases

#### Canada in the 1990s

Canada's federal government launched a large consolidation in its 1995 budget. The budget moved into surplus in fiscal year 1998, and the federal debt ratio fell from a peak of 66.8% to 53.7%. The outside conditions were helpful: [imf](https://www.imf.org/external/pubs/ft/fandd/2011/09/Jonas.htm)[fraserinstitute](https://www.fraserinstitute.org/sites/default/files/budget-that-changed-canada.pdf)

- **Exports and currency:** the IMF (International Monetary Fund) reports that, alongside a much weaker currency after adjusting for price differences, exports contributed over 3 percentage points to average GDP growth in 1993–2000. [elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781616353896/chap03.xml)
- **Borrowing costs:** Canada's central bank cut its policy interest rate in 1996–97 to well below the US level. It reports that lower market rates and a lower dollar softened the drag from the budget. [bankofcanada](https://www.bankofcanada.ca/2000/03/conduct-monetary-policy-live-next-door/)

How much credit belongs to these tailwinds is disputed. One commentator argues against the tailwind story, noting that the currency's slide began well before the 1995 budget. [finance.yahoo.com](https://ca.finance.yahoo.com/news/matthew-lau-comedic-policy-relief-100019583.html)

#### Greece in the 2010s

- **Borrowing costs:** Greece lost the ability to borrow from private markets in the first half of 2010 and relied on official rescue loans. [imf](https://www.imf.org/external/pubs/ft/scr/2013/cr13156.pdf)
- **Currency:** it used the euro, so it had no national currency to depreciate and no interest rate of its own to cut.
- **Exports:** they stayed weak. By 2015 they had not passed their 2008 peak, and the IMF points to delayed reforms and weak euro-area demand, among other causes. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)
- **Slump:** real GDP fell 9.1% in 2011, 7.3% in 2012 and 3.2% in 2013. The IMF attributes the early downturn to several forces together: private money fleeing, lost confidence, the consolidation and shrinking credit. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)

#### How much did the slump eat?

One measure of policy effort strips out the estimated effect of the boom or slump from the primary balance. On that measure, Greece's balance improved by 17.3 percentage points of GDP over 2010–13. The actual primary balance went from −10.5% in 2009 to +0.4% in 2013, about 11 points. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)[imf](https://www.imf.org/external/pubs/ft/scr/2013/cr13156.pdf)

[Inference] The gap of roughly 6 points suggests how much the weak economy offset the effort. It is rough, because the figures come from different data releases, and the slump had causes besides the cuts.

#### Keep the write-down separate

In March 2012 Greece **restructured** its debt, meaning it changed the terms of what it owed, a negotiated form of default. It gave €106 billion of relief from private lenders. Yet total debt fell only from €356 billion at the end of 2011 to €305 billion at the end of 2012, partly because Greece had to borrow to cover the losses this caused its own banks. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)

Rearrange the rule to see what the primary balance does **not** explain:

$$
\underbrace{\left[d_{t-1}\left(\tfrac{1+r}{1+g}-1\right)+j_t\right]}_{\text{interest, growth and jumps}} = d_t - d_{t-1} + p_t
$$

| Year | Debt ratio | Primary balance | Interest, growth and jumps |
| --- | --- | --- | --- |
| 2011 | 172.1 | −3.0 | not calculated here |
| 2012 | 159.6 | −1.4 | $-12.5 + (-1.4) = -13.9$ |
| 2013 | 177.9 | +0.4 | $18.3 + 0.4 = +18.7$ |

These debt and primary balance figures are from the IMF's 2017 review. In 2012 the write-down helped pull the ratio down. In 2013 the ratio jumped despite a small primary surplus. [imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)

#### Side by side

| Question | Canada, 1990s | Greece, 2010s | Non-example |
| --- | --- | --- | --- |
| Deliberate package? | Yes | Yes | **No:** a boom lifts tax receipts with no change in law |
| Export demand | Strong tailwind | Weak | May be strong |
| Borrowing costs | Fell | Market access lost | Not the test |
| Currency | Own, depreciated | Shared euro | Not the test |
| Economy | Kept growing overall | Deep slump | Boom |
| Debt write-down | None | 2012 | None |
| Debt ratio | Fell | Rose overall | May fall, but consolidation gets no credit |

The two ratios are measured differently (Canada's figure is federal government only). Compare their **directions**, not their levels.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Name the two routes by which recession feedback works against a consolidation.

> [!check]- Answer & Why  
> (1) A weaker economy lowers tax receipts and raises support spending, so the **primary balance** improves less than planned. (2) A smaller **GDP** shrinks the bottom of the ratio.
>
> The first affects $p$ and the second affects $g$. Keeping them apart stops you from counting only the budget damage.

> [!question] 2. Discrimination  
> Label each as consolidation, tailwind or headwind, debt restructuring, or none of these.
>
> - (a) Parliament raises sales tax and trims pensions.
> - (b) The main trading partner falls into recession.
> - (c) Lenders agree to accept repayment of only half.
> - (d) The government borrows to rescue a failing bank.

> [!check]- Answer & Why
>
> - (a) **Consolidation:** a deliberate change to taxes and spending.
> - (b) **Headwind:** an outside force that cuts export demand.
> - (c) **Debt restructuring:** it changes what is owed, through $j$.
> - (d) **None of these:** it is a debt jump ($j>0$), often from a contingent liability coming due.

> [!question] 3. Novel transfer  
> Meridia has its own floating currency. Debt is 90% of GDP, the interest rate is 7% and GDP in money terms is expected to shrink 1%. Its package targets a 2% surplus, but the slump will remove 2 points. Its main export customer is entering recession.
>
> A minister says: "We have our own currency, so we will repeat Canada." Calculate next year's ratio and judge the claim.

> [!check]- Answer & Why  
> The actual primary balance is $2-2=0$.
>
> $$
> d_t = 90 \times \frac{1.07}{0.99} \approx 97.3
> $$
>
> The ratio **rises** about 7 points. The claim fails because a currency is only one condition. A cheaper currency has less to work with when the main customer is cutting purchases, and nothing here shows that borrowing costs will fall. You should also ask what currency the debt is in.

> [!question] 4. Spiral link: compared to what?  
> A commentator says: "Greece's ratio rose from 127% to 178%, so the cuts caused all 51 points." What is wrong, and what would you need instead?

> [!check]- Answer & Why  
> The claim compares **before with after**, not **with cuts against without cuts**. The 51 points also mix interest, a shrinking GDP from several causes, continued deficits, bank-related borrowing and a write-down that pushed the other way.
>
> You would need a believable no-package path, including who would have lent the money. An IMF review in 2013 argued that a deep recession was unavoidable, and that defaulting with no new lending would have forced abrupt cuts anyway. The IMF's 2017 review also judged that the scale and speed of the adjustment most likely contributed to worse debt ratios. The IMF helped run these programmes, so weigh its account as an informed but interested one.  
> [imf](https://www.imf.org/external/pubs/ft/scr/2013/cr13156.pdf)[imf](https://www.imf.org/-/media/files/publications/cr/2017/cr1744.pdf)  
> Both points can hold: a slump may have been unavoidable **and** the chosen package may have deepened it.

---

### Retention Anchors

**Primitives**

- **Fiscal consolidation:** deliberate tax rises or spending cuts to improve the primary balance.
- **External tailwinds and headwinds:** export demand, borrowing costs and currency conditions that help or hurt.
- **Recession feedback:** consolidation weakens GDP, which then weakens the budget and raises the ratio.

**Causal edges**

- Package → higher $p$ → lower ratio (direct).
- Package → lower demand → lower GDP → weaker $p$ and a higher ratio (feedback).
- Export demand and currency → $g$; borrowing conditions → $r$ and $g$.
- Write-down → $j$ → debt. It is separate from the budget.

**Refuted**

- ✗ "Austerity always shrinks debt-to-GDP." Greece's ratio rose.
- ✗ "Austerity can never bring the ratio down." Canada's ratio fell.

**Three questions for any consolidation:** What happens to GDP? What outside forces are pushing? Compared with what path?
