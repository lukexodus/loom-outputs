## Capstone: Four Unseen Dossiers

### Advance Organizer

**Goal.** Take a central-bank decision, inflation shock, currency crisis or tariff dispute that you have never seen, and write a full evaluation without prompts. A full evaluation says what is happening, how it spreads, what limits the response, and who pays for it.

**Refresher.** The diagnostic protocol from *A Diagnostic Protocol for Any Macro Episode* is to classify the shock, trace its channels, find the binding constraint, and give a trade-off verdict.

This unit adds two ideas.

- **Interacting shocks** are two or more disturbances whose effects meet. Sometimes they push the same variable, so they reinforce or offset each other. Sometimes one changes *how the other works*. A falling currency usually helps exporters. If local firms also owe dollars, the same fall swells their debts and can shrink spending instead.
- **Policy-mix evaluation** means judging all the tools in use *together*: what each one targets, where they work against each other, and who bears each cost. Raising interest rates while cutting taxes is pressing the brake and the accelerator at once.

**When to use this.** Use it whenever something disturbs prices, jobs, payments with the rest of the world, or who can repay whom.

> [!question] Entry Prediction  
> A country uses the US dollar as its own money. Oil is its major export. The oil price halves, and at the same time the dollar strengthens against other currencies.
>
> 1. Which of these can it use: devaluing its currency, setting its own interest rate, printing money, taxing imports, cutting government spending?
> 2. What do you miss if you analyze the two shocks separately and then add the results?

> [!check]- Answer & Why
>
> 1. It can tax imports (subject to trade rules) and cut spending. It cannot devalue (officially lower its currency's value), set an independent policy rate in the usual way, or print dollars. It has no currency of its own.
> 2. You miss that the second shock removes a cushion against the first. **[Inference]** An oil exporter with a floating currency (one whose price is set by the market) would usually see that currency fall when oil falls, which helps its other exports. Here the country's money *rose* instead.
>
> The naive step that fails is "external gap, so let the currency fall." There is no currency to let fall.

---

### Conceptual Why + Worked Example

#### Why one toolkit is enough

The four kinds of case look different, but they enter the same system through different doors.

| The case arrives as | It first moves | Then always check |
| --- | --- | --- |
| Rate decision | The cost of borrowing | Credit, asset prices, expectations, exchange rate, debt payments |
| Inflation shock | Prices | Jobs, expectations, wages, the import bill |
| Currency crisis | Exchange rate or reserves | Balance sheets, banks, inflation, debt |
| Tariff dispute | The price of imports | Inflation, input costs, exporters, saving versus investment |

Every response works by changing how much people spend, what they spend it on, or how that spending is financed. Each change lands on somebody, so a correct diagnosis never makes the cure free.

#### The episode: Ecuador, 2015 to 2017

- Ecuador has used the US dollar since 2000. Its average oil price was $93.23 from January to September 2014 and $45.37 by December, about 51% lower. [publications.iadb.org](https://publications.iadb.org/publications/english/document/The-Contractionary-Effects-of-Protectionist-Trade-Policy-in-a-Dollarized-Economy.pdf)
- In March 2015 it added temporary extra import taxes, called **surcharges**, of 5% to 45% on nearly 3,000 product categories, 38% of the total. [wto](https://www.wto.org/english/news_e/news17_e/bop_24jul17_e.htm)
- It told the World Trade Organization (WTO) that the aim was to protect its balance of payments against lower oil prices and a stronger dollar. [2009-2017.state.gov](https://2009-2017.state.gov/e/eb/rls/othr/ics/2016/wha/254527.htm)
- After an April 2016 earthquake it extended the measure, and removed it fully by June 2017. [publications.iadb.org](https://publications.iadb.org/publications/english/document/The-Contractionary-Effects-of-Protectionist-Trade-Policy-in-a-Dollarized-Economy.pdf)

#### Step 1: Classify

The oil collapse is a fall in the **terms of trade** (export prices relative to import prices). It cuts export earnings and government revenue. The dollar's rise is a second external shock: imports become cheaper for Ecuadorians and Ecuador's other exports become dearer to foreigners.

*Why this step:* "Oil and the dollar" is a headline. A classification says which flows of money change.

#### Step 2: Trace each shock

- **Oil:** fewer dollars arrive, the external gap widens, government revenue falls, spending is cut or borrowed for, and output and jobs come under pressure.
- **Strong dollar:** imports rise and non-oil exports weaken, so the external gap widens again and local producers lose sales.

*Why this step:* each arrow is a mechanism you can test. "The economy gets worse" is not.

#### Step 3: Cross the chains

Both chains widen the external gap, so they **reinforce** each other. Dollarization also means the usual shock absorber is missing, and the strong dollar moves relative prices the wrong way.

Money matters too. Banks create deposits when they lend, even in dollars. But Ecuador's central bank cannot create new dollar reserves. **[Inference]** A lasting outflow of dollars therefore tightens what banks can safely lend.

*Why this step:* adding two separate analyses would hide the missing absorber.

```mermaid
flowchart TD
    A["Oil price collapses"] --> B["Fewer export dollars"]
    A --> C["Less government revenue"]
    D["US dollar strengthens"] --> E["Imports cheaper, other exports dearer"]
    B --> F["External gap widens"]
    E --> F
    G["No national currency to fall"] -. "removes the cushion" .-> F
    C --> H["Spending under pressure"]
    H --> I["Output and jobs fall"]
    F --> J{"Which tools remain?"}
    J --> K["Surcharge: switch spending"]
    J --> L["Cuts: reduce spending"]
    J --> M["Borrow: postpone adjustment"]
```

#### Step 4: Constrain

The binding constraint is **paying for imports and public spending without a currency of its own**. Devaluation and money printing are out. Borrowing is limited by what lenders will supply.

The trade deficit is not automatically an economic loss. It becomes urgent here because the money that paid for it is drying up.

#### Step 5: Grade the mix

| Tool | External gap | Output and jobs | Government budget | Who pays |
| --- | --- | --- | --- | --- |
| Import surcharge (switches spending) | Narrows | Mixed: may favor local goods, but raises input costs | Gains revenue | Import buyers, firms using imported inputs |
| Spending cuts (reduce spending) | Narrows, as incomes and imports fall | Falls | Improves, by less than the cut | Public workers, service users, suppliers |
| Borrowing abroad | Financed, not narrowed | Cushioned for now | More debt | Future taxpayers |
| Internal devaluation (pushing local wages and prices down) | Narrows slowly | Painful while it happens | Debts feel heavier | Workers and debtors |

*Why this step:* no row helps every goal at no cost.

#### Step 6: Decide

**[Inference] One defensible verdict:** a temporary surcharge, combined with borrowing as a bridge and gradual spending adjustment, makes sense because the exchange rate is unavailable. Its price is high.

- A 2024 Inter-American Development Bank working paper found that the surcharges cut imports, while more exposed importing firms had weaker sales and employment growth. It found no measurable gain for local firms competing with imports. These are comparisons between firms, not a total for the whole economy. [publications.iadb.org](https://publications.iadb.org/publications/english/document/The-Contractionary-Effects-of-Protectionist-Trade-Policy-in-a-Dollarized-Economy.pdf)
- Ecuador told the WTO that the measure let it record a goods trade surplus. A surplus alone does not prove that, because imports also fall when incomes fall. [wto](https://www.wto.org/english/news_e/news16_e/bop_29nov16_e.htm)
- Legality was contested, and WTO members were divided on whether it complied. [wto](https://www.wto.org/english/news_e/news17_e/bop_24jul17_e.htm)

**What would change the verdict?** A brief oil dip would favor borrowing alone. A lasting one means a temporary tax only buys time, and spending or costs must still adjust.

---

### Faded Example: Egypt, March 2024

#### The dossier

- The official rate had been held at 30.85 pounds per dollar for about a year, while the black-market rate had reached as low as 71 pounds per dollar. [investing](https://investing.com/news/economy/egypts-central-bank-raises-interest-rates-by-200-bps-statement-3290383)
- Inflation had hit a record 38% in September 2023. [investing](https://investing.com/news/economy-news/egypt-central-bank-seen-holding-interest-rates-steady-reuters-poll-3596944)
- On 6 March 2024 the central bank raised its key rate by 6 percentage points to 27.75% and floated the pound, and an IMF loan program grew from $3 billion to $8 billion. [ksat](https://www.ksat.com/business/2024/03/06/egypt-floats-its-currency-and-agrees-with-the-imf-to-increase-a-bailout-loan-to-8-billion/)
- Shortly before, Egypt had announced a UAE investment deal expected to deliver $35 billion. [Al Jazeera](https://www.aljazeera.com/amp/news/2024/3/6/egypt-strikes-expanded-8-billion-deal-with-the-imf)
- The pound closed that day at 49.4 per dollar. [swissinfo](https://www.swissinfo.ch/eng/egypt-secures-imf-deal-after-pound-plunge,-bumper-rate-hike/73405180)

#### Steps completed for you

**1. Classify:** a foreign-currency shortage with a peg under strain, plus high inflation. The response combines an exchange-rate change, monetary tightening and outside money.

**2. Trace:** the shortage leads to delayed imports and a black market, which raise costs and limit output. The float raises the official price of dollars, which affects import prices, exporters and foreign-currency debts. The rate rise slows credit, may attract foreign funds and raises borrowers' interest bills.

**4. Constrain:** there were too few dollars to keep supplying them at 30.85.

> [!question] Fill steps 3, 5 and 6  
> **A.** By what percentage did the pound lose dollar value, from 30.85 to 49.4? Why might import prices *not* jump by the full official change?
>
> **B (step 3).** Name two interactions: one involving government debt, and one between the float and the incoming money.
>
> **C (step 5).** Fill the blanks.
>
| Tool | Helps | Hurts | Who pays |
| --- | --- | --- | --- |
| Float | Ends rationing at a false price | ____ | ____ |
| Rate rise | ____ | ____ | Borrowers, job seekers, government budget |
| IMF and UAE money | ____ | ____ | ____ |
>
> **D (step 6).** Give a verdict, its main cost, and one piece of evidence that would reverse it.

> [!check]- Answer & Why  
> **A.** $1 - 30.85/49.4 \approx 37.6\%$. A dollar now costs about 60% more pounds at the official rate, since $49.4/30.85 \approx 1.60$. These are different percentages because their bases differ. **[Inference]** Some importers were already paying black-market prices, and 49.4 is stronger than 71. Pass-through (how much of the currency change reaches prices) could be well below what the official jump suggests.
>
> **B.** A higher rate fights inflation but raises the government's interest bill, which worsens the budget and can raise debt. A float alone, with no dollars available, risks a further plunge. With large inflows, buyers can get dollars and the new rate has a better chance of holding. The money changes how the float works.
>
> **C.**
>
| Tool | Helps | Hurts | Who pays |
| --- | --- | --- | --- |
| Float | Ends rationing at a false price | Dearer imports and foreign-currency debt | Import buyers, dollar debtors |
| Rate rise | Restrains demand and expectations | Credit, output, interest bill | Borrowers, job seekers, government budget |
| IMF and UAE money | Rebuilds dollar supply and confidence | Adds loan obligations and conditions; investment gives investors claims on assets | Future taxpayers; the public, through conditions and assets given up |
>
> **D.** **[Inference]** The combination is defensible because each part covers a weakness in another. The cost is painful: high borrowing costs and a squeeze on real incomes. Persistent shortages and a new black market despite the inflows would reverse the verdict.
>
> Afterwards, inflation was down to 27.5% by June 2024, and the pound had strengthened to about 48.6 by early September. This fits the verdict but does not prove that the package alone caused either change. [investing](https://investing.com/news/economy-news/egypt-central-bank-seen-holding-interest-rates-steady-reuters-poll-3596944)

---

### Boundary Conditions & Failure Modes

#### Where the procedure can break

- **Directions without sizes.** If one force raises output and another lowers it, the net effect is unknown until you have magnitudes. Say what number would settle it.
- **Temporary or lasting.** A central bank may look through a brief price jump. The same response to a lasting one can let expectations drift.
- **Timing.** A tool can help later and hurt now. State both horizons.
- **Weak data.** Official rates, black-market rates and first estimates may tell different stories.
- **Law and enforcement.** Measures to protect the balance of payments should be temporary, preferably work through prices, and apply to imports generally. A legal rule may still be hard to enforce: the WTO's appeals court remained non-functioning as of September 2026. [wto](https://www.wto.org/English/tratop_E/bop_e/bop_info_e.htm)[businessmirror](https://businessmirror.com.ph/2026/09/16/wto-appellate-body-in-limbo-as-trade-wars-continue/)
- **Verdict is not forecast.** A sound decision can be followed by a bad outcome after a new shock.

#### Five claims to reject

| Claim | Why it fails |
| --- | --- |
| "Banks just lend out deposits." | Banks do not simply pass savers' deposits on to borrowers; lending creates deposits. Capital rules, borrower demand and the policy rate still limit it. |
| "A trade deficit is money lost." | The country receives goods and services, paid for by borrowing or selling assets. The risk depends on use, currency and whether the financing can stop. |
| "Government debt works like household debt." | A government can tax and roll over debt, and may issue its own money. Foreign-currency debt or a currency union weakens those powers, as Greece and Japan showed. |
| "Each episode needs its own toolkit." | All four move spending, relative prices and balance sheets. |
| "A correct diagnosis gives a free cure." | Every tool has a cost, a delay or a loser. [bankofengland](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in%20the-modern-economy.) |

---

### Exit Check (Unassisted Problem & Transfer)

The countries and numbers below are **invented for practice**. Close the sections above. Write all six steps for each dossier before opening its answer.

#### Rubric

Score each dossier out of 12. My suggested passing mark is 9, with no zeros.

| Criterion | 0 points | 1 point | 2 points |
| --- | --- | --- | --- |
| Classify | Repeats the headline | Names some shocks | Names all, and whether temporary or lasting |
| Trace | Conclusions only | Partial chains | Mechanisms to prices, jobs, external payments and balance sheets |
| Interact | Treats shocks separately | Says they are linked | Shows what adds, offsets or changes a channel |
| Constrain | No limits named | Lists limits | Identifies which one binds and why |
| Grade the mix | One tool praised | Costs mentioned | Tool by goal, with who pays |
| Decide | No choice | Choice with a cost | Choice, cost and evidence that would reverse it |

#### Dossier A: The rate decision

> [!question] Veldara  
> Veldara has a floating currency and a 3% inflation target.
>
> - Inflation is 7.0%, up from 3.2%. **Core inflation** (excluding food and energy) is 4.2%, up from 3.1%.
> - A drought raised food prices 15%. Food is 30% of the price index. Energy prices are flat.
> - Expected inflation for next year rose from 3.0% to 4.5%.
> - Output is 1% below potential. The estimated neutral real rate is 1.5%.
> - The central bank raises its rate from 5% to 6.5%.
> - Most mortgages have rates that move with the policy rate. Government debt is 90% of GDP, half due within two years.
> - The government announces new spending worth 2% of GDP.
> - A minister says: "Banks have plenty of deposits to lend, so the rate rise will change nothing."
>
> **Evaluate the decision and the whole policy mix.**

> [!check]- Answer & Why  
> **Classify.** A drought supply shock (probably temporary), a government demand boost, and early signs of second-round effects (the first price rise feeding into others). Food supplies $0.30 \times 15 = 4.5$ of the 7.0 points.
>
> **Trace.** The rate rise works through loan costs, credit, asset prices, expectations and the currency. The real rate (rate minus expected inflation) goes from $5 - 4.5 = 0.5\%$ to $6.5 - 4.5 = 2.0\%$, moving from below neutral to above it.
>
> **Interact.** Drought and spending both push prices up. Spending and the rate rise pull demand in opposite directions. If the spending multiplier were 1 (an assumption), the spending alone would take output from 1% below potential to about 1% above. Flexible mortgages speed the squeeze on households. If the full 1.5 points reaches the debt coming due, the annual interest bill eventually rises by about $45\% \times 0.015 \approx 0.7\%$ of GDP.
>
> **Constrain.** A rate rise cannot grow food. The pressing limit is keeping expectations anchored, and they are already drifting.
>
> **Grade.** The rise restrains second-round inflation but costs jobs, strains borrowers and may strengthen the currency at exporters' expense. Broad spending cushions demand but works against the rise and adds debt.
>
> **Decide. [Inference]** Raise the rate, justified by rising core inflation and expectations, not by the drought alone. Replace broad spending with smaller, targeted food support. Cost: weaker demand and higher mortgage payments. Reverse course if core inflation and expectations fall back quickly or unemployment jumps.
>
> **The minister is wrong.** Lending is not limited to handing out existing deposits. A higher rate changes the price of new and flexible-rate loans and the number of borrowers who can afford them.

#### Dossier B: The inflation shock

> [!question] Korriba  
> Korriba imports all its oil and has a floating currency.
>
> - Oil imports equal 4% of GDP. The current account deficit (the broad external gap) is 2% of GDP.
> - The world oil price doubles.
> - Expectations had stayed at 3%. Unions now ask for 10% raises.
> - The government proposes freezing pump prices with a **subsidy** (a payment that holds a price down) costing 3% of GDP. The central bank would finance it by buying government bonds.
>
> Calculate the current account deficit if oil quantity is unchanged. Recalculate if higher pump prices would cut quantity by 10%. Hold everything else fixed. **Then evaluate the proposal.**

> [!check]- Answer & Why  
> **Calculate.** With unchanged quantity, the oil bill is 8% of GDP and the deficit is $2 + 4 = 6\%$. With 10% less oil, the bill is $4 \times 2 \times 0.9 = 7.2\%$ and the deficit is 5.2%.
>
> **Classify.** A cost-push and terms-of-trade shock. The country as a whole has become poorer. Policy can redistribute that loss or delay it, not remove it.
>
> **Trace.** Higher costs raise prices and lower output, the stagflation pattern of 1973 and 1979. A larger import bill puts downward pressure on the currency.
>
> **Interact.** A weaker currency raises the local oil price again. A freeze removes the reason to use less oil, keeping the dollar bill high, while its subsidy cost grows if the currency falls. Money-financed spending supports demand and can weaken both the currency and expectations.
>
> **Constrain.** Expectations and external financing are both under strain.
>
> **Grade.** The freeze lowers measured inflation now and protects drivers, including rich ones. It costs the budget and risks more inflation later. Passing prices through saves oil but hits poor households at once.
>
> **Decide. [Inference]** Reject the money-financed freeze. Pass prices through, send targeted cash to poorer households, pay for it through taxes or ordinary borrowing, and tighten enough to stop a wage-price spiral. Cost: an immediate price jump, lower real incomes and some lost jobs. A shock that clearly lasts only weeks could justify brief price smoothing financed without money creation.

#### Dossier C: The currency crisis

> [!question] Marisal  
> Marisal pegs at 20 pesos per dollar.
>
> - Reserves are $12 billion, falling by $2 billion a month. Imports are $4 billion a month.
> - Foreign-currency debt due within a year is $15 billion.
> - Firms owe $30 billion and earn mostly pesos.
> - Government debt is 70% of GDP, half in dollars. Banks hold many government bonds.
> - Markets expect 28 pesos per dollar if the peg breaks.
> - Options: raise the policy rate from 8% to 25%, float, limit money leaving (**capital controls**), or borrow $15 billion from the IMF with conditions.
> - A politician says: "A government is like a family. Cut spending until the debt is paid."
>
> **Evaluate, with calculations.**

> [!check]- Answer & Why  
> **Calculate.** Reserves cover $12/4 = 3$ months of imports and $12/15 = 0.8$ of debt due. At this pace they run out in 6 months, likely with a crisis sooner. At 28, a dollar costs 40% more pesos. Firms' debt rises from 600 billion to 840 billion pesos. Government debt rises from 70% to $35 + 35 \times 1.4 = 84\%$ of GDP, holding peso GDP fixed.
>
> **Classify.** Capital flight and an attack on a peg, with foreign-currency balance-sheet risk.
>
> **Trace and interact.** A fall in the peso helps export prices but the dollar debts can turn it into a spending collapse. A steep rate rise may keep money at home, but it slows output and lowers bond prices, damaging banks. Fear that others will leave can make refinancing fail.
>
> **Constrain.** Reserves bind first. With free capital movement, a peg also ties interest rates to the job of defending it.
>
> **Grade.** Defending buys time but spends reserves and squeezes borrowers. Floating saves reserves but raises debt burdens and inflation. Controls slow flight but can deter future investment. IMF money raises reserves plus the loan to $27 billion if all of it were available at once (loans usually arrive in instalments), with conditions and repayment.
>
> **Decide. [Inference]** Arrange IMF financing, move to a managed float, use temporary controls, and set rates to limit inflation without crushing banks. Stand ready to lend pesos to solvent banks. Restructure debt if it cannot be repaid on realistic assumptions. Costs fall on dollar borrowers, import buyers, taxpayers and investors facing restrictions. Much larger reserves and small dollar debts would strengthen the case for a defense.
>
> **The family claim fails.** A government can tax, roll over debt and issue pesos, and its cuts reduce other people's incomes. Sharp cuts can shrink GDP and worsen the debt ratio. It still cannot print dollars, so the constraint is real.

#### Dossier D: The tariff dispute

> [!question] Halden versus Ostra  
> Halden has a floating currency, ample reserves and 2% inflation, its target. Output is at potential.
>
> - Its current account deficit is 4% of GDP, and its budget deficit has widened from 3% to 6%.
> - It imposes a 20% tariff on all goods from Ostra only, citing a $60 billion **bilateral** (two-country) deficit.
> - It invokes the balance-of-payments exception.
> - Ostra's goods are 5% of the consumer basket. Assume 90% of the tariff reaches buyers. Some Halden factories use Ostra's parts.
> - Ostra threatens tariffs on Halden's farm exports and files a WTO complaint.
>
> **Evaluate.**

> [!check]- Answer & Why  
> **Calculate.** The direct rise in the price level is about $5\% \times 20\% \times 90\% = 0.9$ percentage points.
>
> **Classify.** A trade-policy shock that raises costs, on top of a government demand boost.
>
> **Trace.** Buyers switch partly to local or third-country goods (**trade diversion**). Factories pay more for parts. The currency may strengthen, offsetting some of the tariff and hurting exporters. Retaliation hits farms.
>
> **Interact.** At potential output, extra government demand leaves little room to replace imports and can widen the saving-investment gap. If price pressure leads the central bank to raise rates, a stronger currency can widen the external gap further. The tariff can cut the Ostra deficit while the overall deficit barely moves.
>
> **Constrain.** **[Inference]** The exception looks weak: there is no reserve shortage, and the measure targets one country rather than imports generally. It also conflicts with **most-favored-nation** treatment, the rule against singling out a member. A panel win for Ostra might still be stalled by appeal if the two have not agreed to another appeal route.
>
> **Grade.** Protected producers may gain. Consumers, parts users, exporters and farmers lose. Revenue offsets only part of the budget gap.
>
> **Decide. [Inference]** Reject the tariff as a fix for the overall deficit. Narrow the budget gap gradually, and help displaced workers directly. Cost: some households pay more tax or receive less. A genuine reserve emergency and a broad temporary surcharge would make the exception claim stronger.

#### Transfer: none of the four doors

> [!question] A novel case  
> Money sent home by workers abroad equals 9% of a country's GDP. It suddenly falls by one third. The currency floats, and the current account deficit was 1% of GDP. Run the six steps briefly.

> [!check]- Answer & Why  
> The loss is 3% of GDP, so with all else unchanged the deficit becomes 4%. **Classify** it as a loss of outside income and foreign currency. **Trace** it to lower household spending and pressure on the currency. **Interact:** depreciation raises the peso value of the money still sent home, but also raises import prices while demand is weak. **Constrain** by checking reserves and foreign-currency debt. **Grade:** rate rises support the currency but deepen the slump; targeted support helps households but adds debt. **Decide [Inference]:** let the currency absorb part of the shock, support the hardest-hit, and raise rates if inflation expectations drift. Use reserves to smooth disorderly moves, especially if the fall is temporary.

---

### Retention Anchors

**The six moves:** Classify, Trace, Cross, Constrain, Grade, Decide.

**Decision triggers**

- Two shocks: ask whether one changes how the other works.
- Foreign-currency debt: recheck the effects of depreciation.
- A peg or shared currency: check which tools are actually left.
- Several policies: put each tool against each goal.

**Invariants**

- A loan creates a deposit, and repayment destroys money.
- An external deficit must be financed.
- Borrowing moves a cost through time.
- Every verdict needs a payer and a condition that would reverse it.

**Error traps**

- Judging a tariff by one bilateral balance.
- Treating a price freeze as removal of a cost.
- Using the household analogy, or assuming governments face no limit.
- Claiming that a policy caused an outcome only because the outcome followed it.
