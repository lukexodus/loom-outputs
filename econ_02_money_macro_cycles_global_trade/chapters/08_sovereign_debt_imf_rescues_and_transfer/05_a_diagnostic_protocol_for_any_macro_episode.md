## A Diagnostic Protocol for Any Macro Episode

### Advance Organizer

**Goal.** You will be able to take a new central-bank decision, inflation shock, currency crisis, or tariff dispute and analyze it from memory in four moves:

1. **Shock classification:** name what moved first and what kind of disturbance it is.
2. **Channel tracing:** follow cause-and-effect links to output, prices, and money crossing the border.
3. **Binding-constraint test:** find the limit that actually restricts what policymakers can do.
4. **Trade-off verdict:** give a judgment, its costs, and the evidence that would change your mind.

A short memory cue is **Classify → Trace → Bind → Judge**.

**What you are building on**

- **Central-bank decisions:** you read one by linking the rate move to the bank's goal, the data, and the risks on both sides.
- **Thailand 1997:** defending a peg (a promised exchange rate) used up reserves, and the later fall of the currency made dollar debts costlier to repay.
- **Import surcharges, 1971 and Ecuador 2015:** an extra charge on imports can partly stand in for a devaluation (a deliberate lowering of the currency's value).
- **IMF programs:** loans buy time (financing), while policy changes shrink the underlying gap (adjustment).

**When to use it.** Use it whenever someone asks, "What is happening, what will it do, and what should be done?"

> [!question] Entry Prediction  
> Two countries both have 9% inflation, and both central banks raise their interest rate by 2 percentage points.
>
> - **Country A** has a spending boom, a floating currency (its price is set mainly by the market), and debts in its own currency.
> - **Country B** is running out of foreign currency, and its government owes large dollar debts that are due soon.
>
> An analyst draws one diagram for both: higher rates reduce spending, so inflation falls. Where does this go wrong?

> [!check]- Answer & Why  
> The diagram may describe much of Country A. It misses the main problem in Country B.
>
> Country B needs **dollars**. A higher local interest rate may persuade some people to keep local money, but it creates no dollars. It also raises borrowing costs and can weaken borrowers and banks.
>
> The same action can have different results because the first disturbance and the limits differ.

---

### Conceptual Why + Worked Example

#### Why the order matters

```mermaid
flowchart TD
    A["1. CLASSIFY<br/>What moved first?"] --> B["2. TRACE<br/>Through which links?"]
    B --> C["3. BIND<br/>Which limit restricts choice?"]
    C --> D["4. JUDGE<br/>What is gained, lost, uncertain?"]
    D -. "New evidence overturns the judgment" .-> A
```

- **Classify first** because a remedy for too much spending may work badly against costlier imported fuel.
- **Trace next** because you cannot test whether something is affordable until you know which payments and prices change.
- **Test limits before judging** because a sensible-sounding policy may be impossible to carry out.
- **Judge last, and keep it open** because forecasts depend on assumptions that can fail.

#### Step 1 tool: the clues

| First disturbance | Typical early clues |
| --- | --- |
| **Demand shock** (spending changes) | Output and inflation pressure move in the same direction |
| **Supply shock** (cost or ability to produce changes) | Output and inflation pressure move in opposite directions |
| **External-financing shock** (foreigners stop supplying funds, or other foreign-currency inflows collapse) | Reserves or the currency fall; lenders demand more for risk |
| **Trade-policy shock** (tariffs or other barriers change) | Prices of affected imports and trade flows change |
| **Surprise policy decision** | Interest rates, asset prices, or the currency move on the announcement |

If a central-bank decision is a **response**, classify the problem it responds to, then trace the decision itself. Also ask whether the disturbance looks temporary or lasting.

#### Step 3 tool: the limit questions

- **Currency of debts:** must payments be made in money the country cannot create?
- **Reserves:** can available foreign currency cover imports and debt coming due?
- **Exchange-rate system:** with money free to cross borders, a country cannot both hold a peg and set interest rates independently.
- **Domestic limits:** are inflation expectations drifting, or are rates already as low as they can usefully go?
- **Legal limits:** do trade agreements restrict the measure?

A constraint is **binding** if loosening it would change what policymakers could realistically choose.

#### Worked example: Sri Lanka, April 2022

**The episode.** Sri Lanka's central bank held the currency around 200 rupees per US dollar from April 2021 to early March 2022 while reserves kept falling. Then it let the rupee go. In April it raised policy rates by 700 basis points. A basis point is one hundredth of a percentage point, so this was 7 percentage points. [media.odi.org](https://media.odi.org/documents/SRI_LANKA_6_Disinflating_an_economy_in_crisis-_the_case_of_Sri_Lanka.pdf)[imf](https://www.imf.org/-/media/files/publications/cr/2023/english/1lkaea2023001.pdf.md)

**Step 1: Classify.**

This is primarily an **external-financing shock**: the country could no longer obtain enough foreign currency. Earlier tax cuts and the pandemic's hit to tourism had left it exposed.

*Why this choice:* several things happened, so choose the disturbance that explains why action was forced. Rising inflation alone would not explain the reserve loss or missed debt payments.

The numbers support it:

- Usable reserves fell from US$7.6 billion at the end of 2019 to US$1.6 billion at the end of 2021. [imf](https://www.imf.org/-/media/files/publications/cr/2023/english/1lkaea2023001.pdf.md)
- In 2021, goods imports were about US$20.6 billion and goods exports about US$12.5 billion. [dailymirror](https://www.dailymirror.lk/print/business-main/Record-trade-deficit-in-Dec-as-imports-top-US-2bn/245-230954)

**Import cover** is the number of months of imports that reserves could pay for:

$$
\text{Import cover}=\frac{1.6}{20.6/12}\approx 0.9\text{ months (goods only)}
$$

**Step 2: Trace.**

```mermaid
flowchart TD
    F["Foreign currency runs short"] --> R["Rupee falls"]
    R --> P["Imports cost more in rupees"]
    P --> I["Inflation rises"]
    R --> D["Dollar debts cost more in rupees"]
    D --> S["Borrower and government stress"]
    H["Policy rate raised"] --> L["Less borrowing and new lending"]
    L --> Y["Lower spending and output"]
    Y --> E["Less demand pressure on inflation and imports"]
    H --> X["Rupee assets pay more"]
    X --> Z["May slow the rupee's fall"]
```

*Why trace two starting points:* one chain shows the problem, and the other shows the response.

Note the lending link. Banks do not simply hand savers' deposits to borrowers. A new bank loan **creates** a deposit. Higher rates reduce new lending, which slows the creation of deposit money.

The currency link is weaker than it looks. A higher rate attracts holders only if the extra return makes up for expected currency losses and the risk of not being repaid.

**Step 3: Bind.**

The binding constraint is **foreign currency**. The rupee lost about 40% of its dollar value in roughly three months, and external debt payments were suspended on 12 April. [imf](https://www.imf.org/-/media/files/publications/cr/2023/english/1lkaea2023001.pdf.md)

*Why this differs from a household:* a government can tax, issue its own money, and often roll over debt (replace maturing loans with new ones). Sri Lanka could create rupees, but it could not create dollars.

*Why the trade gap is not itself a "loss":* imports are goods received. The difficulty was paying for them and servicing debt once foreign funding dried up.

**Step 4: Judge.**

| Verdict part | Judgment |
| --- | --- |
| **Position** | A large rate rise was defensible but could not resolve the crisis alone |
| **Gain** | Restrains inflation expectations and pressure on the rupee |
| **Cost** | Weaker output and jobs; costlier borrowing for firms and government |
| **Still needed** | Foreign financing, debt restructuring (changed repayment terms), and adjustment |
| **Confidence** | High that rates alone were insufficient; lower on the ideal size |
| **Would revise if** | Data showed credit already collapsing and inflation expectations holding steady, which would favor a smaller rise |

The IMF's board later approved a program of nearly US$3 billion in March 2023. Later events help test an analysis, but they cannot show what a different rate rise would have done. [rappler](https://www.rappler.com/business/timeline-sri-lanka-economic-crisis-2022-2023/)

#### Why one diagram is not enough

Your aggregate demand and supply diagram shows pressure on **output and prices**. It has no place for reserves or dollar debts.

Your balance-of-payments ledger shows **how foreign spending is financed**. In 2021, the current-account deficit widened to US$3.3 billion. That deficit had to be matched by foreign borrowing, asset sales, or reserve use. The ledger alone does not tell you what happens to jobs. [cbsl](https://www.cbsl.gov.lk/sites/default/files/cbslweb_documents/publications/AR_2021_presentation_e.pdf)

Use each picture for the question it can answer.

---

### Faded Example

> [!question] Complete the diagnosis: Bank of England, August 2022  
> **Facts at the time**
>
> - The bank raised its policy rate by 0.5 percentage points to 1.75%. Inflation was 9.4% in June and was forecast to pass 13% late in the year.
> - It also projected a recession starting in the final quarter of 2022.
> - The main new pressure was a jump in energy prices. The pound floated.  
>   [bankofengland](https://www.bankofengland.co.uk/monetary-policy-report/2022/august-2022)[lbc](https://www.lbc.co.uk/article/fed72e88df004475a65797a6e304227e-DWzHPL_2/)  
>   **Step 1: Classify.** The first disturbance is a ______ shock, because ______.
>
> **Step 2: Trace.**  
> Energy costs rise → (A) ______ → inflation rises.  
> Energy bills rise → money left for other purchases (B) ______ → output (C) ______.  
> Policy rate rises → new borrowing and lending (D) ______ → demand pressure falls.
>
> Suppose households expect 5% inflation (an assumed number for practice). The approximate real interest rate on a 1.75% rate is (E) ______.
>
> **Step 3: Bind.** Is the main limit foreign reserves, or keeping inflation expectations tied to the target? Why?
>
> **Step 4: Judge.** State one gain, one cost, your confidence, and one observation that would change your view.

> [!check]- Answer & Why  
> **Classify:** a **supply shock**. Costlier energy pushes inflation up while pushing output down. Whether it is temporary matters, because a central bank may look through a brief price jump.
>
> **Trace:**
>
> - (A) firms' production costs and household energy prices rise
> - (B) falls
> - (C) falls
> - (D) falls, so fewer new deposits are created
> - (E) $1.75\%-5\%=-3.25\%$
>
> A negative real rate means borrowing can still be cheap after allowing for inflation, even after a nominal rise.
>
> **Bind:** expectations and the inflation target. The pound floated, so there was no promised exchange rate to defend with reserves. The risk was that high inflation would feed into wage and price setting.
>
> **Judge (one defensible answer):** raising rates helps prevent lasting inflation, at the cost of a deeper downturn. It cannot produce gas or undo the higher import bill. Confidence is moderate. I would favor less tightening if expected inflation and wage growth fell back quickly, and more if they kept climbing.
>
> **A forecast is conditional.** Actual inflation peaked at 11.1% in October 2022. The statistics office estimated it would have been about 13.8% without the government's cap on household energy bills. Policy and prices changed after August, so a lower peak does not by itself show that the reasoning was poor. [icaew](https://www.icaew.com/insights/viewpoints-on-the-news/2022/nov-2022/uk-inflation-reaches-41year-high)

---

### Boundary Conditions & Failure Modes

The protocol organizes reasoning. It does not supply missing facts.

| Where it can break | Warning sign | What to do |
| --- | --- | --- |
| No clear first disturbance | Early data fit two explanations | State both and name the data that would separate them |
| A usual channel is blocked | Deposits are frozen, or money cannot legally leave | Redraw the arrows to match the rules |
| No national exchange rate | Country uses the dollar or shares a currency | Do not predict a national devaluation |
| Expectations shift | People stop believing the inflation target | Do not assume a price jump will fade |
| Outcome replaces reasoning | "It turned out well, so the analysis was right" | Judge using what was knowable, then learn from what changed |
| Legal and economic questions blur | "This tariff is harmful, so it is illegal" | Give separate economic and legal answers |

**A good verdict is neither certainty nor "it depends."** Compare:

- **Weak:** "Inflation will definitely fall."
- **Also weak:** "Many things could happen."
- **Useful:** "I expect inflation to ease, with moderate confidence. I would change that view if core inflation (which leaves out volatile items such as food and energy) rose for several more months."

---

### Exit Check (Unassisted Problem & Transfer)

Close your notes. Write all four steps before opening either answer.

> [!question] Unassisted problem: Meridia's peg  
> Meridia is a fictional country with a pegged currency and free movement of money across its border.
>
> - Usable reserves: US$6 billion
> - Monthly imports: US$3 billion
> - Foreign-currency debt due within 12 months: US$9 billion
> - Expected current-account deficit over the same period: US$4 billion
> - Foreign lenders have just stopped renewing loans.
> - Unemployment is rising, and many local borrowers have interest rates that change with the policy rate.
>
> The central bank proposes raising its rate from 6% to 20% to defend the peg. Calculate import cover and the 12-month foreign-currency shortfall, assuming no new financing. Then diagnose the decision.

> [!check]- Answer & Why  
> **Calculations**
>
> $$
> \text{Import cover}=6/3=2\text{ months}
> $$
>
>
>
> $$
> \text{Foreign currency needed}=9+4=13\text{ billion}
> $$
>
>
>
> $$
> \text{Shortfall beyond reserves}=13-6=7\text{ billion}
> $$
>
> The units are US dollars. Closing only this shortfall would leave reserves at zero.
>
> **Classify:** an external-financing shock, specifically a sudden stop in lending.
>
> **Trace:** lenders stop renewing → demand for foreign currency exceeds supply → reserves fall → devaluation fears grow. A rate rise may slow money leaving, but it also raises loan payments, cuts new lending and spending, and can raise bad loans.
>
> **Bind:** reserves against foreign-currency payments. The peg with free capital movement also ties interest-rate policy to defending the currency.
>
> **Judge:** a rate rise alone is unlikely to hold the peg. It may buy a little time at a high cost in jobs and borrower health. A credible response needs financing or renegotiated repayments plus adjustment. Letting the currency fall is another route, but it raises import prices and the local-currency cost of foreign debts.
>
> **Would revise if:** lenders firmly agreed to renew most loans and new financing restored an adequate reserve buffer. Then a temporary rate defense would be more credible.

> [!question] Transfer: Oslan's tariff dispute  
> Oslan is a fictional country. Its currency floats, its government borrows in that currency, and reserves cover 10 months of imports. Inflation is 4%, above a 2% target.
>
> Its government puts a new 20% tariff on imported steel and machinery only. It says this will shrink the trade deficit and is allowed under World Trade Organization (WTO) rules for balance-of-payments trouble. A trading partner threatens tariffs on Oslan's farm exports.
>
> Assume the affected goods account, directly and indirectly, for 5% of consumer spending, and 80% of the tariff is passed into prices. Estimate the price effect, apply all four steps to the central bank's next decision, and assess the government's two claims.

> [!check]- Answer & Why  
> **Price estimate**
>
> $$
> 0.20\times0.80\times0.05=0.008=0.8\%
> $$
>
> This is roughly a one-time 0.8% rise in the price level. If it all arrives within a year, annual inflation is temporarily about 0.8 percentage points higher than it otherwise would be.
>
> **Classify:** a trade-policy shock that acts partly like a supply shock because production inputs become costlier.
>
> **Trace**
>
> - Tariff → costlier inputs → higher prices and possibly lower output.
> - Tariff → some buyers switch to local producers, which helps those firms.
> - Retaliation → farm exports and farm incomes fall.
> - Lower demand for foreign currency may strengthen Oslan's currency, offsetting part of the tariff and hurting exporters.
>
> **Bind:** for the central bank, the inflation target and expectations matter most. There is no sign of a foreign-financing limit. For the government, trade commitments are a separate legal limit.
>
> **Judge:** holding the rate while signaling readiness to raise it is defensible if expectations stay stable. This avoids adding to the output loss, but risks letting already high inflation persist. A rise is also defensible if you judge that risk to be greater. I would favor raising it if expectations, wages, or core inflation climbed. Confidence is low to moderate.
>
> **Trade-deficit claim:** uncertain. The current-account balance equals national saving minus investment. A tariff narrows the overall gap only if that difference changes. A smaller deficit with one partner or in one product is not enough. A deficit is also not automatically an economic loss.
>
> **WTO claim:** weak on these facts. The exception is aimed at external payments and reserve problems. Reserves look ample, and a charge limited to two industries looks like industry protection, not a measure to control imports generally. A full legal finding would need more facts.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask first |
| --- | --- |
| Rate decision | What problem is the bank responding to? |
| Inflation jump | Spending, costs, or expectations? Temporary or lasting? |
| Falling reserves or currency | What payments are due, and in which currency? |
| Tariff | Who pays more, who switches, who retaliates? |

**Invariants: checks that apply every time**

- Name the first disturbance before recommending a remedy.
- Give every causal arrow a mechanism.
- Separate what policymakers **want** to do from what they **can** do.
- State who gains, who pays, your confidence, and what would overturn the judgment.

**Error traps**

| Trap | Correction |
| --- | --- |
| "One diagram explains it" | Output, financing, and legal questions need different tools |
| "A good analyst is certain" | Give a clear judgment that can be revised |
| "Banks just lend out deposits" | Bank lending creates deposits, within limits such as capital, borrower demand, and interest rates |
| "A trade deficit is a loss" | Ask what was bought and how it is financed |
| "Government debt is just household debt" | Check taxing, money-issuing, and rollover powers, and the debt's currency |

**Recall sentence:** *What moved, how does it travel, what stops us, and what would prove my judgment wrong?*

**Sources:**

- [IMF country report on Sri Lanka, 2023](https://www.imf.org/-/media/files/publications/cr/2023/english/1lkaea2023001.pdf.md)
- [ODI: Disinflating an economy in crisis, Sri Lanka](https://media.odi.org/documents/SRI_LANKA_6_Disinflating_an_economy_in_crisis-_the_case_of_Sri_Lanka.pdf)
- [Daily Mirror: Sri Lanka's 2021 trade data](https://www.dailymirror.lk/print/business-main/Record-trade-deficit-in-Dec-as-imports-top-US-2bn/245-230954)
- [Central Bank of Sri Lanka: 2021 annual report presentation](https://www.cbsl.gov.lk/sites/default/files/cbslweb_documents/publications/AR_2021_presentation_e.pdf)
- [Rappler: Sri Lanka crisis timeline](https://www.rappler.com/business/timeline-sri-lanka-economic-crisis-2022-2023/)
- [Bank of England: Monetary Policy Report, August 2022](https://www.bankofengland.co.uk/monetary-policy-report/2022/august-2022)
- [LBC: Bank of England recession forecast](https://www.lbc.co.uk/article/fed72e88df004475a65797a6e304227e-DWzHPL_2/)
- [ICAEW: UK inflation, October 2022](https://www.icaew.com/insights/viewpoints-on-the-news/2022/nov-2022/uk-inflation-reaches-41year-high)
