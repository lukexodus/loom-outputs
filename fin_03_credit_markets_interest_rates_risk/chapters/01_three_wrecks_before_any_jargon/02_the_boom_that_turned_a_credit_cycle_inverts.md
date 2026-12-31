## The Boom That Turned: A Credit Cycle Inverts

### Advance Organizer

This is the second of three wrecks. In the first, a bank held safe bonds, an interest-rate shock cut their market value, and a run forced it to sell. Here the fragile party is a **borrower** who must keep getting new loans, and the trigger is lenders changing their minds.

The problem this unit solves: **how can a loan look fine for years and then fail all at once?**

Three refreshers:

- **Debt contract:** a borrower owes a lender stated amounts at stated times.
- **Equity cushion:** equity is assets minus liabilities, the loss you can absorb before you owe more than you own.
- **Safe-bond bank:** something can be worth enough if held patiently and still fail you if you must sell today.

> [!question] Entry Prediction  
> In 2004 Dana buys a $200,000 house with $10,000 of her own money and a $190,000 **mortgage** (a loan with the house as collateral). She pays **interest only**, so the $190,000 owed never shrinks. The rate is a low 4% for two years, then jumps. Dana can spare $10,000 a year.
>
> 1. What must happen in 2006 for Dana to keep the house?
> 2. Could she default in 2008 with the same income and no earlier missed payment?

> [!check]- Answer & Why
>
> 1. She needs a **new loan** that repays the old one before the higher rate bites. Her budget cannot carry the jumped rate.
> 2. Yes. Her survival depends on a future lender saying yes. That decision can change even though Dana has not.

---

### Intuition to Formalism (Concreteness Fading)

#### The concrete scene

Dana's starter interest is $0.04 \times 190{,}000 = \$7{,}600$ a year, which fits her $10,000.

After two years the contract sets a new rate equal to the **short-term rate plus 6 percentage points**. Even with the 2004 short-term rate of 1%, that is 7%, or $13,300 a year. The loan never worked on its own.

It works only through **refinancing**: taking a new loan to repay an old one, before the old one comes due or turns unaffordable.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![A borrower on a sinking stepping stone waits while a lender on the riverbank holds the next stone.](Attachments/ch01_it02_v1.jpg)
*Each stone holds only for a while; someone else controls the next one.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

In the picture, the sinking stone is the **current low-rate loan**, the next stone is **refinancing**, and the water is the **unaffordable higher rate**. The analogy breaks in one place: real stones do not get scarcer when other people fall in, but loans can.

#### Two kinds of interest rate

A **short-term rate** is the yearly rate on borrowing repaid soon, such as in a few months. A **long-term rate** is the yearly rate on borrowing repaid far off, such as in ten years.

Usually the long-term rate is higher, because lenders want extra for tying money up. When the short-term rate is **above** the long-term rate, that is a **rate inversion**.

The **central bank** (in the US, the Federal Reserve) strongly steers very short-term rates. It raised its target from 1% in mid-2004 to 5.25% in mid-2006, a rise of 425 basis points. Long-term rates moved much less, and by late 2006 the short rate sat above the long rate.

#### The representational picture: a stylized 2004–2009

The rates below are rounded approximations of US history. The house values and lending limits are invented for Dana.

A **lending standard** is a condition you must meet to get a loan. One example is the largest loan a lender allows, as a percentage of the house's value.

| Year | Short rate | Long rate | Dana's house | Max loan | What happens |
| --- | --- | --- | --- | --- | --- |
| 2004 | 1.00% | 4.6% | $200,000 | 95% | Buys |
| 2006 | 5.25% | 4.8% | $230,000 | 95% | Refinances |
| 2008 | 2.00% | 3.7% | $195,000 | 80% | Refused |
| 2009 | near 0% | 3.3% | $170,000 | 80% | Forced sales spread |

The long and short rates here are base rates for very safe borrowing. Households pay more on top.

#### Worked example: the same test, two answers

**2006, step 1: can Dana stay on the old loan?** The new rate is $5.25 + 6 = 11.25\%$, so interest is $21,375. This exceeds $10,000. *Why it matters:* she must refinance.

**Step 2: is the house enough collateral?** The limit is $0.95 \times 230{,}000 = \$218{,}500$, which covers $190,000. *Why it matters:* the lender will advance enough to repay the old loan.

**Step 3: can she pay the new loan at first?** A new two-year starter rate of 5% costs $9,500. It fits. Dana refinances. *Why it matters:* no default is recorded, so the old loan looks like a success.

**2008, step 1: the second starter period ends.** The new rate is $2 + 6 = 8\%$, or $15,200. She must refinance again.

**Step 2: collateral.** The limit is $0.80 \times 195{,}000 = \$156{,}000$. She owes $190,000 and is $34,000 short. *Why it matters:* without that cash, no new loan repays the old one.

**Step 3: forced sale.** Dana cannot pay, so she defaults. A rushed sale fetches $175,000. The lender is $15,000 short, and Dana loses the house and her down payment.

Notice that just before the sale, her house ($195,000) was worth more than her debt ($190,000). She **could not pay now**. After the forced sale she also **owed more than she had**. In a panic, the first problem can turn into the second.

#### The abstract rules

Let $m$ be the maximum loan fraction, $V$ the house value, $B$ the balance owed, $r$ the new rate and $A$ the amount the borrower can pay per year. Refinancing needs **both**:

$$
m \times V \ge B \qquad \text{and} \qquad r \times B \le A
$$

For rates, define the gap $g$:

$$
g = r_{\text{long}} - r_{\text{short}}, \qquad g < 0 \text{ means inverted}
$$

In the table, $g$ goes from $+360$ basis points (2004) to $-45$ (2006) to $+170$ (2008).

#### Faded example

> [!question] Finish Lee's test  
> Lee owes $270,000, interest only, and can pay $15,000 a year. Lee's starter rate is ending, and the old loan would jump to 9%. A new loan would charge 5%, with a limit of 90% of house value.
>
> **Given:** staying costs $0.09 \times 270{,}000 = \$24{,}300$, so Lee must refinance.
>
> **You complete:** can Lee refinance if the house is worth $310,000? If it is worth $280,000?

> [!check]- Answer & Why  
> Payment test: $0.05 \times 270{,}000 = \$13{,}500 \le 15{,}000$. It passes in both cases.
>
> At $310,000 the limit is $279,000, which covers $270,000. Lee refinances.
>
> At $280,000 the limit is $252,000. Lee is $18,000 short and is refused unless she has that cash. The house is still worth more than the debt, but the test uses $mV$, not $V$.

---

### First-Principles Mechanism & Misconceptions

#### Why can short rates sit above long rates?

A ten-year lender can compare one long loan with a string of short ones. So, as a simplified rule, the long rate is about the **average of expected short rates, plus an extra for waiting**.

Suppose the short rates expected over five years are 5.25%, 4.25%, 3.25%, 3.25% and 3.25%. Their average is 3.85%. Add 0.50 points for waiting and the long rate is 4.35%, below today's 5.25%. Inversion often means lenders expect short rates to **fall later**, frequently because they expect a weaker economy.

It can also squeeze lenders. One that borrows at 5.25% short and lends at 4.8% long loses 45 cents per $100 per year on that loan. Real banks often pay depositors less than the central bank's rate and charge borrowers more than the base long rate, so the squeeze is usually milder than this.

#### The loop

```mermaid
flowchart TD
    A["Short-term rates rise"] --> B["Higher payments after starter period"]
    A --> C["Some lenders earn less on new loans"]
    B --> D["Borrowers must refinance"]
    C --> E["Lenders tighten standards"]
    D --> F["Refinancing refused"]
    E --> F
    F --> G["Defaults and forced sales"]
    G --> H["House prices fall"]
    G --> I["Lenders take losses"]
    H --> F
    H --> E
    I --> E
```

The **lending-standard swing** is the movement from loose conditions to tight ones and back. In the boom, rising prices let struggling borrowers refinance, so few defaulted. Lenders read that as safety and loosened further. In the turn, the same links ran in reverse.

#### Misconception 1: "Tighter lending only responds to defaults"

> [!question] Predict  
> Dana's house stays at $200,000. She has missed nothing and owes $190,000. The only change is that the loan limit drops from 95% to 80%. What happens when she needs to refinance?

> [!check]- Answer & Why  
> **Refute:** the limit falls from $190,000 to $160,000. She is $30,000 short. If she cannot find it and cannot afford the higher rate, she defaults. The tightening came first and **caused** the default.
>
> **Repair:** tightening is both effect and cause. In US history, missed payments were already rising in 2006–2007, and lenders tightened in response. That tightening then produced more defaults.

The two forces also compound. Using Dana's 2006 and 2008 figures:

| What changes from 2006 | Loan limit | Shortfall on $190,000 |
| --- | --- | --- |
| Only the price falls | $185,250 | $4,750 |
| Only the standard tightens | $184,000 | $6,000 |
| Both | $156,000 | $34,000 |

#### Misconception 2: "An inversion is a countdown timer"

> [!question] Predict  
> Rates invert today. Can you name the month the crash will begin?

> [!check]- Answer & Why  
> **Refute:** no. The 2006 inversion came more than a year before the recession (a broad fall in economic activity) that began in December 2007. The inversion that started in 2022 lasted about two years, and no US recession had been declared by the time it ended in 2024.
>
> **Repair:** an inversion is a **warning about conditions and expectations**. It contains no date, and the expectations behind it can be wrong. Dana broke in 2008, after the inversion had already ended. What mattered to her was when **her** loan needed renewing and what lenders would offer then.

---

### Contrasting Cases

|  | Dana | A small factory owner | Sam (non-example) |
| --- | --- | --- | --- |
| Borrowing | Two-year starter mortgage | One-year loan, renewed each year, for machines that pay off over ten | 30-year mortgage, rate fixed, payment affordable |
| Needs a new loan soon? | Yes | Yes | No |
| Lenders pull back | Refinance refused | Renewal refused, although the factory may be profitable | No immediate effect |
| House or asset value falls | Collateral test fails | Harder to renew | Equity shrinks, but payments continue |

Sam can owe more than the house is worth and still not default, as long as he keeps paying and need not sell. Lower value alone does not set a deadline. Sam could still default if, for example, he lost his income.

| Short rate, then long rate | Inversion? | Reason |
| --- | --- | --- |
| 2% then 5% | No | Long is above short |
| 6% then 7% | No | Both are high, but long is above short |
| 3% then 2.5% | Yes | Short is above long, although both are low |

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain, in a causal chain, how a borrower who has always paid on time can end up in default.

> [!check]- Answer & Why  
> The loan is affordable only for a while, so the borrower must refinance. Lenders tighten, or the collateral falls in value, or both. The new loan is too small or too costly to replace the old one. The higher payment cannot be met, and default follows. Past punctuality does not supply the missing cash.

> [!question] 2. Discrimination  
> Which of these is a rate inversion, and which is a lending-standard swing?
>
> (a) The short rate rises from 2% to 4% while the long rate is 5%.  
> (b) Lenders that accepted a 5% down payment now require 25%.  
> (c) The short rate is 4.5% and the long rate is 4%.

> [!check]- Answer & Why  
> (a) Neither. Short rates rose but remain below long rates.  
> (b) A lending-standard swing toward tight. It concerns the conditions for getting a loan.  
> (c) An inversion, with $g = -50$ basis points. It says nothing by itself about any one lender's conditions.

> [!question] 3. Novel transfer  
> A company owns a warehouse worth $11 million and $0.5 million in cash. It owes $8 million, due in six months. It expected to refinance, but lenders now offer at most 50\% of the warehouse's value. A rushed sale would fetch $7 million. What happens?

> [!check]- Answer & Why  
> Today, assets are $11.5 million and liabilities $8 million, so equity is $3.5 million.
>
> The new loan limit is $5.5 million. With cash, the company can raise $6 million and is $2 million short.
>
> A rushed sale plus cash gives $7.5 million, still $0.5 million short, so the lender is not fully repaid and equity is gone. A positive cushion on paper did not protect a company that had to find the money by a fixed date. It might escape with more time, a patient buyer or a new owner adding money.

> [!question] 4. Spiral link  
> Compare Dana with the bank that bought safe bonds. What plays the role of the depositors' run? In each debt contract, who can demand what, and when?

> [!check]- Answer & Why  
> The bank owes depositors, who can ask for their money at once. Dana owes her mortgage lender payments on set dates, with a much higher payment after the starter period.
>
> The run corresponds to **new lenders refusing to lend**: money that the borrower was counting on disappears. In both cases a deadline forces a sale at a poor time. The difference is that Dana's old lender cannot simply demand everything early in this story. Her deadline comes from the rate jump written into her contract.

---

### Retention Anchors

**Primitives**

- **Refinancing:** a new loan repays an old one.
- **Short-term vs long-term rate:** the yearly price of borrowing repaid soon vs far off.
- **Rate inversion:** short rate above long rate.
- **Lending-standard swing:** loan conditions move between loose and tight.

**Causal edges**

- Loan works only if refinanced → borrower depends on a future lender.
- Rising prices and loose standards → easy refinancing → few visible defaults → looser standards.
- Tight standards or falling collateral → refusal → default → forced sale → lower prices → tighter standards.
- Cannot pay now → forced sale at a low price → may end up owing more than you have.

**Refuted**

- "Lenders only tighten after defaults." Tightening can also cause them.
- "Inversion fixes the crash date." It warns, gives no date, and can be followed by no recession.
- "A borrower who has always paid is safe." Check what must be renewed, and when.
