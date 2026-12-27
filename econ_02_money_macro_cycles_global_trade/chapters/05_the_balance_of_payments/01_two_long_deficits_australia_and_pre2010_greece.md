## Two Long Deficits: Australia and Pre-2010 Greece

### Advance Organizer

**Where this fits:** this unit opens up the Balance of Payments, the record of how a country deals with the rest of the world. The next unit turns what you learn here into a formal ledger.

**The problem it solves:** a headline says, "Our country has a huge trade deficit." Should you worry? Two real episodes show why the headline alone can't answer that.

- **Australia** bought more from abroad than it sold for most of roughly four decades, up to the late 2010s.
- **Greece** also did so in the 2000s. In 2010 it could no longer borrow on terms it could afford, and needed emergency loans from euro-area governments and the International Monetary Fund (IMF), an institution that lends to countries in trouble.

**Two refreshers**

- *Balance sheets (ch00.it06):* every financial claim is one party's asset (something it holds) and another's liability (something it owes).
- *Spending is income (ch02.it02):* what a buyer spends on something, its seller receives.

**Words for this unit**

- **Exports:** goods and services sold to foreigners.
- **Imports:** goods and services bought from foreigners.
- **Trade balance:** exports minus imports. Below zero is a **deficit**, above zero is a **surplus**.

> [!question] Entry Prediction  
> Country A and Country B each export 100 and import 120 every year. Which is in more danger? Choose A, B, "equal" or "can't tell", and write down what else you would want to know.

> [!check]- Answer & Why  
> **Can't tell.** The two numbers show the size of the gap. They don't show how it was paid for, what the extra goods were used for, or what must be paid back later. Those three facts carry most of the risk.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: where does the extra 20 come from?

A country sells 100 of wool and ore abroad and buys 120 of cranes, cars and medicine. Foreign sellers want the full 120.

**Worked Example 1**

| Step | Action | Why |
| --- | --- | --- |
| 1 | $100 - 120 = -20$ | The trade balance is a deficit of 20. |
| 2 | Exports pay for 100 of the imports. | Money earned from foreigners can be spent on foreign goods. |
| 3 | Borrow 15 from a foreign bank. | The country gives an **IOU**, a promise to repay with interest. |
| 4 | Sell foreigners a share in a local port company worth 5. | The country gives up **ownership**, including future profits from that share. |
| 5 | $100 + 15 + 5 = 120$ | The imports are fully paid for. |

So the country did not get 20 of extra goods for free. It handed over **claims**: a debt and a piece of an asset.

#### Representational: two sides of the same trade

```mermaid
flowchart LR
    W["Rest of the world"] -->|"Goods and services worth 120"| H["Home country"]
    H -->|"Goods and services worth 100"| W
    H -->|"IOU worth 15"| W
    H -->|"Port company share worth 5"| W
```

#### Abstract: the rule

$$
\text{Trade balance} = X - M
$$

Here $X$ is exports and $M$ is imports. When goods and services are the only things paid for across the border:

$$
M - X = \text{new borrowing from foreigners} + \text{assets sold to foreigners}
$$

"Assets sold" includes spending down things already owned abroad, such as money held in a foreign bank.

The two ways of **financing** (paying for) a deficit behave differently:

|  | Borrowing | Selling ownership |
| --- | --- | --- |
| What foreigners get | Interest and repayment | A share of profits |
| If the project fails | The debt is still owed | The foreign owner shares the loss |
| If the project succeeds | Lender gets only what was promised | Foreign owner shares the gain |

#### The deciding question: what did the funds become?

"**Use of foreign funds**" means what the borrowed or raised money was spent on. Picture two economies with the same deficit and the same size of loan.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Side-by-side comparison. Both economies receive the same loan. One builds a port whose exports help repay it. The other uses up the goods and still owes the debt.](Attachments/ch05_it01_v1.jpg)
*Same loan, different leftovers: only the left economy has built a new way to repay.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

**Worked Example 2.** Both borrow 20 at 5% interest, so the first year's interest is $20 \times 0.05 = 1$.

- **Port economy:** the port improves the trade balance by 3 a year, after running costs. It pays 1 of interest and repays 2 of the loan. *Why it works:* the new earnings exceed the interest. If they start at once and last, the loan is cleared during the ninth year.
- **Consumption economy:** nothing new is earned. Suppose it borrows each year's interest too. After ten years it owes $20 \times 1.05^{10} \approx 32.6$. *Why:* interest is charged on earlier interest (compound growth).

> [!question] Faded Example: your turn  
> A country borrows 40 at 5% to build a stadium. It improves the trade balance by 1.5 a year. Find (a) the first year's interest, (b) the debt after one year if all 1.5 goes to the lender and the rest is borrowed, and (c) your verdict.

> [!check]- Answer & Why  
> (a) $40 \times 0.05 = 2$.  
> (b) $40 + 2 - 1.5 = 40.5$.  
> (c) The debt **grows**. Building something lasting is not enough. It has to produce enough to cover what the funding costs. This counts money returns only, and a stadium may have other value to residents.

### First-Principles Mechanism & Misconceptions

#### Why a claim must leave

Foreign sellers give up goods in exchange for something: other goods now, or a claim on the future. A deficit and its financing are therefore two sides of the same dealings. Lenders' willingness to lend also helps make the large purchases possible.

**Where the simple rule stops:** money also crosses borders as interest, profit payments and gifts. These change how much a country must borrow or sell. Australia is a clear case. Its trade deficit averaged about 1½% of GDP from 1980 to the mid-2000s. Its wider gap, which includes interest and profits paid to foreigners, was around 4½% of GDP. The next unit records these items separately. [rba](https://www.rba.gov.au/publications/rdp/2007/2007-02/optimality-sustainability-empiracal.html)[rba](https://www.rba.gov.au/publications/rdp/2007/2007-02/conclusion.html)

#### Australia: what came in

During the 2000s mining boom, Australia imported much expensive equipment, including machinery for processing liquefied natural gas. A large share of mining investment was funded by foreign companies taking ownership, not only by loans. Later, the added production capacity, helped by high prices for what Australia sells, raised export earnings. [Statement on Monetary Policy – November 2011 Box B: The Mining Sector and the External Accounts +2](https://www.rba.gov.au/publications/smp/2011/nov/box-b.html)

The story is not purely one of investment. Research at Australia's central bank also found signs that Australians preferred to consume sooner than people elsewhere. [rba](https://www.rba.gov.au/publications/rdp/2007/2007-02/optimality-sustainability-empiracal.html)

#### Greece: what came in

Greece's trade deficit was about 11.5% of GDP in 2008, far larger than Australia's average. Consumption was high: households' share was 73% of GDP, against 57% across the euro area, in figures from around the crisis. The IMF describes the pre-crisis gaps as driven largely by the government sector. Some funds did go into building, including homes, but a home earns little from foreigners. [Greece Trade Summary +2](https://wits.worldbank.org/CountryProfile/en/Country/GRC/Year/2008/Summary)

|  | Australia | Pre-2010 Greece |
| --- | --- | --- |
| Size of trade gap | Usually modest | Very large by 2008 |
| Prominent use of funds | Business investment, notably mining | Consumption and government spending |
| Form of funding | Loans and ownership | Heavy government borrowing |

**[Inference]** Use of funds helps explain the different outcomes, but it is not the only cause. Size, form of funding and other conditions covered later also differed. These are not two identical countries with one changed feature.

A country is also not one giant household. Its "borrowing" is the total of many households, firms and a government, each with separate promises.

#### Misconception 1: "A trade deficit is a loss"

> [!question] Predict  
> A firm that spends 120 and earns 100 has lost 20. A country imports 120 and exports 100, using the extra 20 to buy cranes and paying with a 20 loan. How much has its net worth (assets minus liabilities) changed at the moment of purchase?

> [!check]- Answer & Why  
> **Refute:** zero. It gained cranes worth 20 and a debt of 20: $20 - 20 = 0$.  
> **Repair:** importing is an exchange. If the extra goods were instead consumed, net worth would fall by 20, because the debt remains and no asset does. Judge what is left behind and what it can earn. A firm that borrows to buy a machine hasn't made a loss by doing so either.

#### Misconception 2: "A better trade balance means a stronger economy"

> [!question] Predict  
> A country's trade deficit shrinks sharply. Must its economy be doing better?

> [!check]- Answer & Why  
> **Refute:** no. Greece's deficit shrank by 10% of GDP between 2007 and 2012, during a severe slump. The improvement came from lower imports, while exports fell.  
> **Repair:** ask *why* the balance moved. Selling more is different from being unable to afford purchases. A surplus country is also collecting claims on foreigners, and those borrowers can default. [pure.royalholloway.ac.uk](https://pure.royalholloway.ac.uk/files/26649214/arkolakis_doxiadis_galenianos_greek_trade_adjustment_september_2014.pdf)

### Contrasting Cases

| Case | What happens | Judgment |
| --- | --- | --- |
| **1. New mine** | Deficit pays for equipment. Foreigners buy part of the mine. | Can raise future earnings. Profits are shared with the foreign owners. |
| **2. Spending spree** | Deficit pays for everyday consumption. The government borrows abroad, year after year. | Riskier: debt accumulates with no matching new earning power. |
| **3. Drought year** | Deficit pays for imported food, using a one-time loan. | Consumption, yet possibly sensible if the drought passes and income can repay. |
| **Non-example** | Exports equal imports. The government spends more than it taxes and borrows from its own citizens. | A **budget deficit**, but **not** a trade deficit. |

The lesson from case 3 is that "consumption" does not automatically mean "bad". Ask whether the need is temporary and how repayment will happen.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> In your own words: what does a country give when imports exceed exports, and why must it give anything?

> [!check]- Answer & Why  
> It gives foreigners claims: IOUs, ownership of assets, or assets it already held abroad. Sellers don't hand over the extra goods for free, so whatever exports don't pay for must be covered another way.

> [!question] 2. Discrimination  
> A country's trade deficit falls from 8% to 5% of GDP. A reporter says, "It is now paying down its foreign debt." Is that right?

> [!check]- Answer & Why  
> **Not on this evidence.** A smaller deficit is still a deficit. It is a flow that still needs new borrowing or asset sales. A smaller rate of adding is not a reduction in the stock. The debt could fall through other transactions, such as selling assets to repay it, but the trade figure does not show that.

> [!question] 3. Novel transfer  
> Veldora exports 200 and imports 230 in each of three years. Each year, a foreign company pays 20 for a share of a new copper mine, which buys imported equipment. The government also borrows 10 abroad to raise pensions.  
> (a) Show that the funding matches the gap, and total each source over three years.  
> (b) Which part is more worrying, and why?  
> (c) A minister proposes a large **tariff** (a tax on imports) to end the deficit. Name one cost this could have.

> [!check]- Answer & Why  
> (a) The gap is $230 - 200 = 30 = 20 + 10$. Over three years, there is 60 of ownership sold and 30 borrowed.  
> (b) The **pension borrowing** is more worrying. It builds no new export earnings and must be repaid even if times turn bad. The mine stake has no fixed repayment and the foreign owner shares the risk, though some future profits will go abroad.  
> (c) The tariff could make mine equipment more expensive, delaying or cancelling a project that might have raised export earnings. Pensions are a real need too, but the question is how to pay for them over time.

> [!question] 4. Spiral link: IOUs over time  
> A country owes 50, due now. A project it funded yields 3 a year toward interest. To roll over (replace old debt with new), lenders raise the rate from 4% to 9%. What changes?

> [!check]- Answer & Why  
> Yearly interest rises from $50 \times 0.04 = 2$ to $50 \times 0.09 = 4.5$. The project covered the old interest with 1 to spare. It now falls 1.5 short. The country must find the money elsewhere, borrow more, or risk default. A debt that looked manageable can stop being so when it has to be renewed.

### Retention Anchors

**Primitives**

- Trade balance = exports − imports.
- A deficit is financed by borrowing or by selling assets.
- Use of funds: what did the extra purchasing become?

**Causal edges**

- Imports exceed exports → claims go to foreigners.
- Funds raise future earnings by more than they cost → repayment gets easier.
- Funds are used up, or earn less than the interest → debt burden can grow.
- Renewal at a higher rate → a once-manageable debt can become unaffordable.

**Refuted**

- "Deficit means loss." An import is an exchange, so check what is left and what is owed.
- "A better balance means strength." A collapse in imports can improve it.

**Four questions for any deficit:** How big? Paid for how? Used for what? Repaid from what?
