## Borrowing Into Fragility

### Advance Organizer

So far you have asked whether a project, company or deal is **worth** more than it costs. This chapter turns to **where the money comes from**.

The problem this unit solves is that a business can look worth owning and still fail to get through a bad year, because of how it was paid for.

Two refreshers:

- **Lenders and owners** (ch00.it04): a lender holds a fixed promised claim and is paid first. Owners get whatever is left.
- **Operating profit to free cash flow** (ch02.it03): take off tax, add back depreciation, then subtract long-lived asset spending and any increase in working capital.

> [!question] Entry Prediction  
> Two bakeries are identical: same ovens, street, customers and prices. One borrowed a little to open, the other borrowed a lot. Sales at both fall by 20% for a year.
>
> Which changes between them: the cash the bakery operations produce, the chance of missing a payment, or both? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Only the chance of missing a payment.** The ovens and customers do not know who paid for them, so both bakeries produce the same operating cash. What differs is how much of that cash is already promised to a lender.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bakery, two ways of paying for it

Opening either bakery costs $400,000.

|  | Light bakery | Heavy bakery |
| --- | --- | --- |
| Borrowed | $80,000 | $240,000 |
| Put in by owners | $320,000 | $160,000 |
| Share borrowed | 20% | 60% |
| Loan payment each year | $20,000 | $60,000 |
| Cash reserve at the start | $10,000 | $10,000 |

**Financial leverage** means paying for part of a business with borrowed money. The Heavy bakery has more of it.

The yearly loan payment is its **debt service**: the interest plus the repayment of borrowed money that falls due in that period. The loan contract sets it in advance. A slow year does not shrink it.

#### Worked example: walk both through a good year and a bad year

**Step 1. Find the cash the operations produce.** Do this first, and without looking at the loan, because it is the same for both. Flour and other ingredients cost 40% of sales. Rent, wages and depreciation total $200,000 whatever happens. Tax is 25% of operating profit. (Any effect of borrowing on the tax bill is set aside here.)

|  | Good year | Bad year |
| --- | --- | --- |
| Sales | $500,000 | $400,000 |
| Ingredients (40%) | $200,000 | $160,000 |
| Rent, wages, depreciation | $200,000 | $200,000 |
| Operating profit | $100,000 | $40,000 |
| After 25% tax | $75,000 | $30,000 |

Depreciation is added back, and an equal amount is spent replacing equipment, so the two cancel. Working capital does not change. **Cash available for debt service** is therefore $75,000 in the good year and $30,000 in the bad year.

Notice that sales fell 20% but cash fell 60%, because rent and wages did not fall with sales.

**Step 2. Subtract the fixed payment.** This shows whether the year's own cash keeps the promise.

| Cash minus debt service | Light | Heavy |
| --- | --- | --- |
| Good year | $75,000 − $20,000 = **+$55,000** | $75,000 − $60,000 = **+$15,000** |
| Bad year | $30,000 − $20,000 = **+$10,000** | $30,000 − $60,000 = **−$30,000** |

**Step 3. Use the reserve on any gap.** Savings can carry a business through a shortfall. Heavy's $10,000 reserve covers only part of its $30,000 gap, leaving **$20,000 it cannot pay**.

**Step 4. Give the verdict.** Both survive the good year. Only Light gets through the bad year with its promise kept.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Two identical bakeries with equal money in their tills. The one with a small loan payment pays it and has cash left over. The one with a large loan payment cannot cover it and shows a gap.](Attachments/ch05_it01_v1.jpg)
*Same bad year, same till. The size of the fixed payment decides whether cash is left over or falls short.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

In the picture, the **same till takings** meet a **small loan payment** on one side, leaving **cash left over**, and a **large loan payment** on the other, where the **payment falls short**.

#### Representational: the chain of cause

```mermaid
flowchart TD
    S["Sales vary year to year"] --> C["Cash available for debt service"]
    F["Rent and wages do not fall with sales"] --> C
    C --> Q{"Does cash cover debt service?"}
    D["Debt service is fixed by contract"] --> Q
    Q -->|Yes| P["Lender is paid, owners keep the rest"]
    Q -->|No| R{"Does the reserve cover the gap?"}
    R -->|Yes| W["Paid this time, cushion is thinner"]
    R -->|No| X["Financial distress: payment cannot be met"]
```

#### Abstract: the invariant rule

Let $C$ be the cash available for debt service in a period, $D$ the debt service due, and $R$ the reserve at the start.

$$
\text{Cushion} = C - D
$$

$$
\text{The payment can be met if } C + R \ge D
$$

$C$ moves with the business. $D$ is set by the contract. **The more debt service you fix, the smaller the fall in cash needed to break the promise.**

You can also reverse-solve for that breaking point. Starting from good-year cash, the largest fall that still covers the payment from the year's own cash is:

$$
\text{Break-even fall} = \frac{C_{\text{good}} - D}{C_{\text{good}}}
$$

- Light: $(75{,}000 - 20{,}000) / 75{,}000 \approx 73\%$
- Heavy: $(75{,}000 - 60{,}000) / 75{,}000 = 20\%$

The bad year cut cash by 60%. That is inside Light's limit and far beyond Heavy's.

> [!question] Faded Example: the laundromat  
> A laundromat produces $90,000 of cash available for debt service in a good year and $54,000 in a bad year. Version A owes $30,000 a year. Version B owes $70,000 a year. Each holds a $12,000 reserve.
>
> Steps 1 and 2 for the good year are done: A has +$60,000 and B has +$20,000.
>
> Complete the bad year, apply the reserve, give a verdict, and find each version's break-even fall.

> [!check]- Answer & Why
>
> - **A:** $54{,}000 - 30{,}000 = +24{,}000$. It pays from the year's own cash and keeps its reserve.
> - **B:** $54{,}000 - 70{,}000 = -16{,}000$. The $12,000 reserve still leaves it **$4,000 short**.
> - **Break-even falls:** A is $60/90 \approx 67\%$ and B is $20/90 \approx 22\%$.
>
> The actual fall was 40%. It lies between the two limits, so the same year is uncomfortable for one and unpayable for the other.

### First-Principles Mechanism & Misconceptions

#### Why the fixed promise creates fragility

Owners can receive nothing in a year without any contract being broken, because their claim is only to what is left. A lender's claim is different: paying less than promised breaks the agreement.

So when cash falls, the owners' leftover absorbs the fall first. Once the leftover and the reserve are used up, something else has to give.

**Financial distress** is the condition in which a business is struggling, or is unable, to meet its promised payments, and that struggle starts to change what it does. It might:

- skip oven maintenance,
- pay suppliers late,
- sell equipment in a hurry,
- turn down a project with a positive net present value because there is no cash for it, or
- borrow again on harsh terms.

Distress can therefore damage the operations themselves. A skipped repair today can mean less bread and less cash next year. It also begins before any formal bankruptcy, and it does not always end in one.

#### Boundary conditions

- **Timing matters.** A year's total can cover the payments while one month cannot, for example when customers pay late.
- **Steadiness matters.** A business with very stable cash can carry more debt service than one with swinging cash.
- **Reserves run out.** Heavy's good year leaves $15,000. Rebuilding what one bad year takes (a $30,000 gap) needs two good years.
- **Lenders may renegotiate.** They can delay or reduce payments, or lend again to repay the old loan (**refinancing**). None of this is guaranteed, and it is hardest to get when the business looks weak.

#### Misconception: "Debt is cheaper than owners' money, so more always helps"

> [!question] Predict  
> An adviser says: "The bank charges 8%, while owners expect 15%. Every dollar we move from owners to the bank makes our money cheaper. Borrow as much as the bank will lend."
>
> What has this argument failed to check?

> [!check]- Answer & Why  
> **Refute:** It compares two rates and never compares debt service with bad-year cash. The Heavy bakery used more of the lower-rate money, and it is the one that could not pay.
>
> **Repair:** Lenders often accept a lower rate because they are paid first and hold a fixed promise. That same promise is what the business must meet in a bad year. A low interest rate does not mean a low chance of distress.
>
> "The bank will lend it" is not a test either. A lender's forecast can be wrong too.
>
> This does not show that all debt is bad. Light carried its loan safely through the bad year. It shows that **"more always helps" is false**.

With sales as the unknown, the point is sharper. Cash available is $0.75 \times (0.60 \times \text{Sales} - 200{,}000)$. Setting it equal to debt service shows that Light covers its payment until sales fall to about $378,000, a drop of about 24\%. Heavy falls short below about $467,000, a drop of **under 7%**.

### Contrasting Cases

All cases below are invented for practice. Look for the same comparison in each: cash that can vary against payments that are fixed.

| Case | What looks reassuring | Cash vs. debt service | What is really going on |
| --- | --- | --- | --- |
| **Warehouse business case** | A discounted cash flow (DCF) model reports net present value of $1,240,318 | Year 1: $200,000 vs. $360,000 | The project cannot pay during start-up |
| **Acquisition paid with loans** | Buyer promises $5 million of yearly synergies | $9 million without synergies vs. $12 million | Survival depends on synergies arriving |
| **Toll road partnership** | Ministry says traffic risk is now private | Actual $36 million vs. $48 million | The public may still be drawn back in |
| **Non-example: Light bakery** | Nothing special | $30,000 vs. $20,000 | A bad year, but no distress |

**Warehouse.** The seven-digit answer is precise, which does not make it accurate: it is only as good as its assumptions. The model also valued operating cash without ever checking it against the loan schedule, year by year. With a $50,000 reserve, year 1 is still $110,000 short.

**Acquisition.** At least $3 million of the promised $5 million must arrive every year just to meet payments. That is a load-bearing assumption. The buyer also paid a premium, and the loan must be repaid whether or not the synergies that justified it appear.

**Toll road.** Here a public–private partnership (PPP) means a private company builds and runs the road under a concession contract. The company borrowed, and traffic fell short. If it cannot pay, the public still needs the road. The government may face a rescue, a renegotiation or taking the road back. What it actually owes depends on the contract, and sometimes the private lenders and owners bear the loss. Moving a loan off the government's books (its record of what it owes) does not by itself remove every risk to the public.

**Non-example.** Light's cash fell by 60%, which hurts its owners. It still paid what it promised from that year's cash. A fall in cash alone is not financial distress.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in two or three sentences why the same bad year can leave one of two identical businesses safe and the other in distress.

> [!check]- Answer & Why  
> Both produce the same operating cash, which falls in the bad year. Debt service is fixed by contract and does not fall with it. The business that fixed more of its cash in advance has a smaller cushion, so a smaller fall leaves it unable to pay.
>
> A complete answer names **variable cash**, **fixed payments** and the **cushion** between them.

> [!question] 2. Discrimination  
> Which business is in financial distress?
>
> - **A.** A debt-free firm whose cash halves, but which pays every bill.
> - **B.** A firm profitable over the year that cannot pay its March loan instalment because customers pay late and it has no reserve or credit.
> - **C.** A firm with large loans and very steady cash that comfortably covers every payment.

> [!check]- Answer & Why  
> **B.** Profit for the year does not pay an instalment due before the cash arrives.
>
> A had a bad year but broke no promise. C has high leverage, but leverage and distress are different things: leverage is how the business is funded, and distress is trouble meeting the promises.

> [!question] 3. Novel transfer  
> A solar farm sells power under a long fixed-price contract. A ski resort depends on snowfall. Each averages $100,000 of cash a year, owes $70,000 a year and holds $15,000 in reserve.
>
> The solar farm's cash ranges from $90,000 to $110,000. The resort's ranges from $40,000 to $160,000. Which survives its worst year?

> [!check]- Answer & Why  
> **The solar farm.** Its worst year leaves $90{,}000 - 70{,}000 = +20{,}000$.
>
> The resort's worst year gives $40{,}000 - 70{,}000 = -30{,}000$. After the reserve it is still $15,000 short.
>
> The averages and the loans are identical. **The bad-year cash decides**, so a debt level that suits one business can break another.

> [!question] 4. Spiral link: who is exposed on the toll road?  
> Recall the two kinds of claim and the toll road that came back. A concession company forecast $80 million of yearly cash and owes $55 million of debt service. Actual cash is $44 million, with no reserve.
>
> How far could cash fall below forecast before lenders were affected? Who loses first, and why is "the government carries no risk" unsafe?

> [!check]- Answer & Why
>
> - **Breaking point:** $(80 - 55)/80 \approx 31\%$. Actual cash is 45% below forecast.
> - **Order of loss:** owners lose their leftover first, falling from a forecast $25 million to nothing. Lenders are then $11 million short, although they rank ahead of owners. Being paid first does not guarantee being paid.
> - **Public exposure:** the road is still needed, and failure of the private company can lead to a public rescue or take-back. Check what the contract guarantees and what the government could not allow to stop. Signing a PPP does not settle either question.

### Retention Anchors

**Primitives**

- **Financial leverage:** funding partly with borrowed money.
- **Debt service:** interest and repayment due in a period.
- **Cushion:** cash available minus debt service.
- **Financial distress:** trouble meeting promised payments that starts to change what the business does.

**Causal edges**

- More borrowing → more fixed debt service → smaller cushion.
- Cash falls + fixed payment → leftover shrinks → reserve is used → distress if a gap remains.
- Distress → cuts and forced choices → possibly weaker future cash.

**Refuted misconceptions**

- "Debt has a lower rate, so more is better." Check bad-year cash against the payments.
- "A precise positive net present value means the plan is safe." Check each period's cash.
- "A PPP removes all public risk." Ask what happens if the private company cannot pay.

**The habit to keep:** take one business, run a good year and a bad year at each debt level, and see which version still pays.
