## From Policy Rate to Prices: Transmission Channels

### Advance Organizer

You have seen **how a central bank holds the overnight rate in place**: what it pays on deposits sets a floor, and what it charges for loans sets a ceiling.

That leaves a puzzle. The policy rate applies to very short loans, mostly between banks. How can changing it affect whether a family buys a house, or how fast bread prices rise?

The answer is called **monetary transmission**: the chain of cause and effect from the central bank's decision to spending, output and inflation. This unit follows four routes, or *channels*.

Two refreshers:

- **IOUs over time:** borrowers pay interest, may need to **roll over** debt (replace an old loan with a new one), and may **default** (fail to pay).
- **Aggregate demand and supply:** total planned spending and total production plans together determine output and the price level.

> [!question] Entry Prediction  
> Priya is taking out no new loans. She has a job, a home loan whose interest rate is fixed, and a **bond** (an IOU that can be sold to someone else). Her bond pays $103 one year from now. She bought it for $100 when the one-year interest rate was 3%.
>
> That rate now jumps to 5%.
>
> 1. If she sells the bond today, will she get more than $100, less, or exactly $100?
> 2. Can the rate rise affect her in any other way?

> [!check]- Answer & Why
>
> 1. **Less, about $98.10.** A buyer can now lend $100 elsewhere and get $105 next year, so nobody will pay $100 for a promise of only $103.
> 2. **Yes.** Her employer may find borrowing costlier, banks may lend less to her employer's customers, and her next pay rise may be smaller if people expect lower inflation. Her fixed loan payment stays the same, but that is only one link to the rate.

### Intuition to Formalism (Concreteness Fading)

#### A concrete episode: the United States, 2022–2023

Inflation in consumer prices reached about 9% in mid-2022. The US central bank, the Federal Reserve, raised its policy rate range from 0–0.25% in March 2022 to 5.25–5.50% by July 2023.

The effects showed up in several places:

- **Home loans.** The typical rate on a new 30-year home loan went from about 3% to above 7%. On a $300,000 loan, the monthly payment at 3\% is about $1,265. At 7% it is about $1,996. This is the **borrowing-cost channel**: borrowing costs more and saving pays more, so people choose to spend less.
- **Asset values.** Market prices of existing bonds fell sharply. This is the **asset-price channel**: a change in rates changes what things people already own are worth.
- **Bank lending.** Surveys showed US banks making it harder to get loans. This is the **bank-credit channel**: banks become less willing to lend.
- **Beliefs.** The Federal Reserve stressed that it would bring inflation down. To the extent people believed this, they had less reason to build large price and wage rises into their plans. This is the **expectations channel**.

Inflation fell to roughly 3% by mid-2023. Do not credit all of that fall to higher rates, because disrupted supplies were also recovering.

#### Why an existing bond loses value when rates rise

Priya's bond promises a fixed $103. The promise does not change when rates change. What changes is the alternative open to a buyer.

A buyer will pay only the amount that, lent at today's rate, would grow into $103. So with price $P$ and interest rate $i$ (written as a decimal):

$$
P \times (1+i) = 103 \quad\Longrightarrow\quad P = \frac{103}{1+i}
$$

At 3%, $P = 103/1.03 = 100$. At 5%, $P = 103/1.05 \approx 98.10$.

For a single payment $F$ arriving in $n$ years, compound growth gives:

$$
P = \frac{F}{(1+i)^n}
$$

A higher $i$ means a bigger number on the bottom, so a **lower price**. Waiting longer makes the effect larger:

| Bond (single payment) | Price at 3% | Price at 5% | Change in price |
| --- | --- | --- | --- |
| Pays $103.00 in 1 year | $100 | $98.10 | about −1.9% |
| Pays $134.39 in 10 years | $100 | $82.51 | about −17.5% |

The 10-year holder is stuck with the old, lower return for much longer, so buyers demand a much bigger discount. (This assumes the rate for each length of loan rises by the full 2 percentage points.)

#### The picture: four channels, connected

```mermaid
flowchart TD
    P["Central bank raises policy rate"]
    P --> B["Borrowing-cost channel: borrowing costs more, saving pays more"]
    P --> A["Asset-price channel: bonds, shares, houses worth less"]
    P --> C["Bank-credit channel: banks less willing to lend"]
    P --> E["Expectations channel: people expect weaker spending and lower inflation"]
    A -.->|"weaker collateral and bank capital"| C
    B --> D["Aggregate demand lower than otherwise"]
    A --> D
    C --> D
    E --> D
    D --> Y["Output lower, unemployment higher than otherwise"]
    Y --> I["Inflation lower than otherwise"]
    E --> W["Smaller planned price and wage rises"]
    W --> I
```

**Collateral** is property a lender can take if the borrower does not repay, such as a house. When its price falls, the lender is less protected.

#### The abstract rule

**Other things equal, a higher policy rate makes aggregate demand lower than it would otherwise have been. That lowers output and inflationary pressure. Expectations can also act on price-setting directly.** A rate cut pushes each link the opposite way.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 300" role="img" style="max-width:440px;width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>A policy-rate rise shifts aggregate demand left (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M60 25 V250 H405" /></g>  
<line x1="90" y1="230" x2="360" y2="60" stroke="`#d97706`" stroke-width="3" />  
<line x1="150" y1="50" x2="370" y2="220" stroke="`#2563eb`" stroke-width="3" />  
<line x1="80" y1="50" x2="300" y2="220" stroke="`#2563eb`" stroke-width="3" stroke-dasharray="8 5" />  
<g stroke="currentColor" stroke-dasharray="3 4" fill="none" opacity="0.6"><path d="M60 128 H251 V250" /><path d="M60 153 H213 V250" /></g>  
<circle cx="251" cy="128" r="4" fill="currentColor" />  
<circle cx="213" cy="153" r="4" fill="currentColor" />  
<path d="M181 80 H128 M128 80 l9 -5 M128 80 l9 5" stroke="currentColor" stroke-width="1.5" fill="none" />  
<g fill="currentColor">  
<text x="10" y="18">Price level</text>  
<text x="300" y="290">Real GDP (output)</text>  
<text x="362" y="58">Supply</text>  
<text x="372" y="222">AD before</text>  
<text x="294" y="238">AD after</text>  
<text x="38" y="125">P1</text>  
<text x="38" y="163">P2</text>  
<text x="246" y="267">Y1</text>  
<text x="200" y="267">Y2</text>  
</g>  
</svg>

*(svg_diagram)* The demand part of the story: weaker spending moves the economy from (Y1, P1) to (Y2, P2). In a growing economy with rising prices, read this as *slower growth and lower inflation than otherwise*. It need not mean that prices actually fall. The diagram leaves out any direct effect of expectations on the supply curve.

#### Worked example: one decision, traced completely

The invented country of Norvale raises its policy rate from 3% to 5%. Assume other loan rates rise by the same 2 points.

| Step | What happens | Why it happens |
| --- | --- | --- |
| **Borrowing cost** | Lina's $50,000 oven loan goes from 6\% to 8\%, so yearly interest goes from $3,000 to $4,000. The oven adds $3,500 a year before interest, so she cancels. | The project paid for itself at the old rate but not at the new one. |
| Same channel, existing debt | Dev owes $200,000 at a **variable rate** (one that resets as market rates change). Yearly interest goes from $10,000 to $14,000. He spends less. | He borrowed long ago, yet has $4,000 less each year for other things. |
| **Asset price** | Ana's 10-year bond falls from $100 to $82.51. She puts off a holiday. | Her net worth is lower. |
| **Bank credit** | Harbor Bank's bonds lose value and more borrowers look likely to default. It demands more collateral and rejects some firms. | Losses thin its capital, and each new loan looks riskier. |
| **Expectations** | Employers and unions who expected 6% inflation now expect 4% and agree smaller wage rises. | They believe the central bank will succeed, so they need less protection against rising prices. |

Cancelled ovens and holidays are lost sales for someone else. That person's income falls and they spend less too, which is the spending multiplier at work.

#### Faded example: now a rate cut

Norvale later cuts the policy rate from 5% to 4%. The first step is done for you.

- **Borrowing cost:** Dev's loan rate falls 1 point, saving him $2,000 a year, so he can spend more.

> [!question] Complete the other three
>
> 1. **Asset price:** A bond pays $105 in one year. Find its price before and after the cut.
> 2. **Bank credit:** What happens to banks' willingness to lend, and why?
> 3. **Expectations:** What might firms now do with their price plans?

> [!check]- Answer & Why
>
> 1. $105/1.05 = 100$ before and $105/1.04 \approx 100.96$ after. A fixed payment is worth more when the alternative return is lower.
> 2. It tends to rise. Higher asset values support capital and collateral, and cheaper payments make default less likely.
> 3. If they expect stronger spending and somewhat higher inflation, they may plan larger price rises. This depends on how they read the cut. If they read it as a sign of serious trouble, they may become more cautious instead.

### First-Principles Mechanism & Misconceptions

#### Why one short-term rate reaches so far

A bank that can earn a safe return at the central bank will not normally lend to a risky borrower for less. Savers and investors compare returns in the same way. So a higher policy rate raises the bar for many other loans and assets.

Rates on longer loans also depend on where people expect the policy rate to be in future. A decision that was widely expected may therefore be reflected in loan rates and asset prices *before* it is announced. US home loan rates started rising before the first increase in March 2022.

**Boundary conditions.** The strength of each channel varies:

- Variable-rate debt passes a change on to existing borrowers. Fixed-rate debt shields them until they roll over or move.
- Savers earn more when rates rise, which offsets part of the effect. Spending usually still falls, partly because borrowers tend to have a higher marginal propensity to consume than savers.
- The expectations channel depends on trust. Without it, people may keep raising prices whatever is announced.
- Rate rises work against inflation largely by restraining demand. They cannot grow more wheat or pump more oil. Against cost-push inflation, the price of lower inflation can be lost output.

These four are not a complete list. The value of a country's currency is another route, left outside this unit.

#### Misconception 1: "Rate changes matter only to new borrowers"

> [!question] Predict  
> Tom owes nothing and plans to borrow nothing. He works for a company that builds new houses. Is he safe from a rate rise?

> [!check]- Answer & Why  
> **Refute:** No. Fewer buyers can afford new loans, so the builder sells fewer houses and may cut Tom's hours.
>
> **Repair:** One person's spending is another's income. A rate change reaches new borrowers, holders of variable-rate or rolled-over debt, savers, asset owners, and people whose jobs depend on any of these.

#### Misconception 2: "A rate decision works through one channel"

> [!question] Predict  
> Suppose every existing loan in a country has a fixed rate, and nobody was planning a new one. Would a rate rise do nothing?

> [!check]- Answer & Why  
> **Refute:** No. Asset prices can still fall, banks holding those assets can become more cautious, and expectations can shift.
>
> **Repair:** The channels run side by side and feed each other. Blocking one weakens transmission without necessarily stopping it.

#### Misconception 3: "Banks just lend out deposits, so higher rates that attract savers mean more loans"

> [!question] Predict  
> Banks start paying savers more. Does that hand the banking system a bigger pile of money that it then lends?

> [!check]- Answer & Why  
> **Refute:** A bank creates a new deposit when it makes a loan. Moving savings from one bank to another does not create a new pile for the whole system.
>
> **Repair:** Deposits matter to each bank as a source of funding and reserves, and their cost affects profit. Lending depends on creditworthy demand, expected profit, risk and capital. A rate rise can weaken all of these.

### Contrasting Cases

The first two cases look alike because a loan does not happen in either. Ask **who says no**.

| Case | What you observe | Classification | Deciding feature |
| --- | --- | --- | --- |
| A | A café owner sees the new loan rate and drops her plan to expand. | Borrowing cost | The **borrower** says no because of the price. |
| B | A café owner will pay the new rate, but the bank now refuses her. | Bank credit | The **bank** says no. |
| C | A family cuts spending after the market value of its bonds falls. | Asset price | No loan is involved; net worth changed. |
| D | A retailer plans a smaller price rise because it expects lower inflation. | Expectations | A belief about the future changes a price today. |
| Non-example | A family cuts spending after the government raises income tax. | Not monetary transmission | Demand falls, but the cause is a tax decision. |

In supply-and-demand terms, case A is a movement along the demand curve for loans: the price changed. Case B is a shift in the supply of loans: at the same rate, the bank offers less.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> A bond pays $1,040 in one year. The one-year rate rises from 4% to 7%. Find both prices and explain the change without relying on the formula.

> [!check]- Answer & Why  
> The prices are $1040/1.04 = 1000$ and $1040/1.07 \approx 971.96$.
>
> A buyer can now get a better return elsewhere. The old bond's payment cannot rise, so its price must fall until buying it earns the same 7%, assuming equal risk.

> [!question] 2. Discrimination  
> Classify each case:
>
> - (a) A couple puts off buying a car because the new monthly payment is too high.
> - (b) A builder accepts the higher rate, but the bank demands collateral he does not have.
> - (c) A supermarket chain trims planned price rises because it expects inflation to slow.
> - (d) A factory cuts output because a flood destroyed its supplier.

> [!check]- Answer & Why
>
> - (a) **Borrowing cost:** the buyers choose not to borrow at that price.
> - (b) **Bank credit:** the lender tightens its terms.
> - (c) **Expectations:** beliefs change price-setting directly.
> - (d) **Not transmission:** this is a supply disruption, with no central-bank decision in the causal chain.

> [!question] 3. Novel transfer  
> Borealia's central bank cuts its rate from 5% to 3%. Most home loans have variable rates. Banks have just suffered large losses and barely meet their capital requirements. Trace all four channels. Which one is likely to be weakened, and what follows for demand and inflation?

> [!check]- Answer & Why
>
> - **Borrowing cost:** payments on existing and new loans tend to fall, supporting spending.
> - **Asset price:** bond, share and house prices tend to rise, improving net worth and collateral.
> - **Bank credit:** this is the weakened channel. Thin capital can stop banks expanding loans even when funding is cheaper.
> - **Expectations:** confidence may improve, or the cut may be read as bad news.
>
> Demand and inflation will tend to be higher than without the cut, though weak bank lending limits the boost. A rise is not guaranteed if other things worsen at the same time.

> [!question] 4. Spiral link: loans, money and Silicon Valley Bank  
> (a) How can a rate rise slow the growth of broad money without the central bank taking anyone's deposit?
>
> (b) Silicon Valley Bank failed in 2023. How does the bond-price rule help explain why it was short of both cash and value?

> [!check]- Answer & Why  
> (a) Fewer new loans means fewer new deposits are created, while repayment of old loans continues to destroy money. If new lending slows enough relative to repayment, broad money can even shrink.
>
> (b) The bank held many long-term bonds bought when rates were low. Rising rates cut their market value. When depositors withdrew, it needed cash and sold bonds at a loss. That revealed the damage to its capital and helped trigger a much larger run. The problem of **value** made the problem of **cash** far worse.

### Retention Anchors

**Primitives**

- **Borrowing-cost channel:** the price of borrowing and the reward for saving change.
- **Asset-price channel:** the value of what people already own changes.
- **Bank-credit channel:** banks' willingness to lend changes.
- **Expectations channel:** beliefs about the future change spending, wages and prices today.

**Causal edges**

- Rate up → borrowing costlier and saving more rewarding → demand restrained.
- Rate up → asset prices down → weaker net worth, collateral and bank capital.
- Banks more cautious → fewer loans → fewer new deposits → demand restrained.
- Lower demand → lower output and inflation than otherwise.
- Lower expected inflation → smaller price and wage rises.
- Bond with a fixed payment: rate up → price down, usually by more when payment is further away.

**Refuted misconceptions**

- Rate changes reach far beyond people taking new loans.
- There are several connected channels, not one.
- Banks do not simply pass depositors' money on to borrowers.
