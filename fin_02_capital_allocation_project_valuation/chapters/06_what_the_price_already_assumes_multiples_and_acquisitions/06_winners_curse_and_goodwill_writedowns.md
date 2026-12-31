## Winner's Curse and Goodwill Write-Downs

### Advance Organizer

In the last unit, *Premiums and Synergies*, you saw who gets the value in a deal. The buyer gains only if standalone value plus synergies, minus integration costs, exceeds the price.

This unit answers two follow-up questions:

1. **Before the deal:** why does the buyer who *wins* a bidding contest so often pay too much?
2. **After the deal:** how do the company's accounts eventually show it, and how can they hide it?

From *Measuring Returns* you also need one idea: the return on **new** money can be far below the average return on old money.

> [!question] Entry Prediction  
> A jar of coins is auctioned to 30 people. Nobody can open it. Each person privately estimates the contents and writes down one bid. The highest bid wins and pays that amount. Across the group, the estimates are about right *on average*.
>
> Over many such auctions, will the winner usually gain money, roughly break even, or lose money? Why?

> [!check]- Answer & Why  
> **The winner tends to lose money** if people bid close to their own estimates. The jar does not go to the average person. It goes to the person with the highest bid, who is usually someone whose estimate was far too high. A group can be right on average while its most extreme member is badly wrong.
>
> Classroom experiments with coin jars, notably by Bazerman and Samuelson, found this pattern.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: the jar

<!-- tapestry-visual:start id=ch06.it06.v1 -->
![Bidders surround a sealed coin jar, each imagining a different amount. The one imagining the most wins and pays more than the jar contains.](Attachments/ch06_it06_v1.jpg)
*One true value, many guesses: the auction picks the biggest guess.*
<!-- tapestry-visual:end id=ch06.it06.v1 -->

In the picture, **one jar, one value** stands for a business that would be worth about the same to any of the bidders. The thought bubbles are their valuations. **What winner pays** minus **what it holds** is the overpayment.

**Where the analogy breaks:** coins can be counted the next morning. A company's value can only be estimated, over years. It may also truly be worth more to one owner than to another.

#### Representational: a worked deal

All figures are illustrative, in $ millions. A target company, Harbor Foods, is for sale.

- It earns after-tax operating profit (NOPAT) of 100 a year, with no growth. Assume replacing worn-out assets costs about the same as depreciation, so cash flow is also 100.
- The required return is 10%, so its standalone value is $100 / 0.10 = 1{,}000$. That is also its market price before the sale.
- Each bidder could add the same synergies. Their true size is 30 a year, worth $30 / 0.10 = 300$. We generously assume they start at once, are certain, and cost nothing to achieve.
- So Harbor is truly worth **1,300** to any of them. No bidder knows this figure.

Five bidders each build a discounted cash flow (DCF) model, which turns forecast cash into a value today. Each shaves 80 off its estimate to leave itself a gain.

| Bidder | Estimate of value | Sealed bid | Gain it *expects* | Gain it would *really* get (1,300 − bid) |
| --- | --- | --- | --- | --- |
| A | 1,150 | 1,070 | 80 | +230 (does not win) |
| B | 1,220 | 1,140 | 80 | +160 (does not win) |
| C | 1,300 | 1,220 | 80 | +80 (does not win) |
| D | 1,350 | 1,270 | 80 | +30 (does not win) |
| **E** | **1,480** | **1,400** | 80 | **−100 (wins)** |

The five estimates average exactly 1,300. The only bid above true value is the one that wins.

**Why it happens, step by step:**

1. Nobody knows the true value, so estimates scatter around it.
2. Bids follow estimates, so the highest estimate produces the highest bid.
3. The seller accepts the highest bid. This *selects* the bidder with the largest upward error.
4. That error exceeded the 80 cushion, so E overpays.

E's model may show 1,480.0 to the decimal place. That is precision, not accuracy.

#### Abstract: the invariant rule

Each estimate is the true value $V$ plus an error. If everyone shaves the same margin:

$$
\text{winning bid} = V + \text{largest error} - \text{margin}
$$

The winner loses whenever the largest error exceeds the margin. Here: $1{,}300 + 180 - 80 = 1{,}400$.

This is the **winner's curse**: in a contest for something of uncertain but broadly shared value, winning is itself bad news about your estimate.

### First-Principles Mechanism & Misconceptions

#### When the curse bites

| Condition | Effect |
| --- | --- |
| More bidders | The highest of many guesses tends to sit further above the truth, so shave **more** |
| Greater uncertainty | Errors are wider, so shave more |
| Value truly differs by owner | The high bidder may simply be the best user, so the curse is weaker |
| Bidders allow for the curse | They bid lower and can avoid it |
| Open rising-price auction | The price stops near the runner-up's limit, which can soften the curse but not remove it |

The practical defense is a **walk-away price** set before bidding starts. Ask: "If I win, it means the others thought it was worth less. Would I still want it at this price?"

#### What the accounts record: goodwill

A **balance sheet** is a company's record of what it owns (assets) and owes (liabilities) on a given date.

After the purchase, the buyer lists Harbor's **identifiable** assets: items that can be named and valued separately, such as plants, stock, patents and brands. Each is recorded at **fair value**, an estimate of what it would fetch in a normal sale. Liabilities are subtracted. Suppose the result is 900.

$$
\text{Goodwill} = \text{price paid} - \text{identifiable net assets} = 1{,}400 - 900 = 500
$$

Goodwill is **not** the same as the premium:

| Measure | Price minus what? | Amount |
| --- | --- | --- |
| Acquisition premium | Standalone market value (1,000) | 400 |
| Goodwill | Fair value of identifiable net assets (900) | 500 |

Goodwill is not automatically waste. It can stand for real things, such as a trained workforce or achievable synergies. It is the part of the price that has to be justified by future performance.

#### Returns including the premium paid

Harbor's own books showed 625 of invested capital, so it earned $100 / 625 = 16\%$. That was the **old owners'** return. The buyer's new money is the full 1,400:

| Return measured on | Calculation | Versus 10% required |
| --- | --- | --- |
| Harbor's old capital | $100 / 625 = 16\%$ | Looks excellent |
| Price paid, no synergies | $100 / 1{,}400 = 7.1\%$ | Falls short |
| Price paid, all synergies | $130 / 1{,}400 = 9.3\%$ | Still falls short |

**The rule:** judge an acquisition on profit gained divided by *everything paid to get it*, including the premium and any integration spending.

#### The write-down

Two years later, synergies are only 10 a year, so NOPAT is 110. Accounting rules require goodwill to be checked for **impairment**, meaning the recorded amount can no longer be recovered from the business. Under international (IFRS) and US rules, public companies check at least yearly.

In simplified form:

- **Carrying amount** (what the books show for Harbor): 1,400, assumed unchanged since purchase
- **Recoverable amount** (what it is now judged to be worth): $110 / 0.10 = 1{,}100$
- **Impairment:** $1{,}400 - 1{,}100 = 300$

Goodwill falls from 500 to 200, and reported profit that year takes a 300 charge. Under both sets of rules, a goodwill write-down cannot later be reversed.

```mermaid
flowchart TD
    A["Estimates scatter around true value"] --> B["Highest estimate tends to win"]
    B --> C["Cash leaves: price exceeds value"]
    C --> D["Goodwill recorded in the books"]
    C --> E["Return on price paid is too low"]
    D --> F["Later write-down admits the gap"]
    E --> F
```

> [!question] Predict: was anything lost?  
> The finance chief says: "The 300 write-down is non-cash. Not a single dollar left the company, so shareholders lost nothing." What is right and what is wrong here?

> [!check]- Answer & Why  
> **Predict:** it is tempting to agree, because no cash moves on the day of the write-down.
>
> **Refute:** the cash left when the deal was paid for. The buyer handed over 1,400 and holds something now judged to be worth 1,100. Every year it needs $10\% \times 1{,}400 = 140$ but earns 110. That shortfall of 30, continuing forever, is worth $30 / 0.10 = 300$ today, which matches the write-down.
>
> **Repair:** "non-cash" describes the *timing of the bookkeeping*, not the absence of a loss. The 300 splits into 100 of overpayment that existed even if every promise had been kept, plus 200 from synergies that did not arrive. Paying in shares would not change this: the old owners would have given away part of their company for too little.

#### Two traps after the write-down

**The return jumps.** Reported capital for Harbor drops to 1,100, so the return becomes $110 / 1{,}100 = 10\%$. Nothing about the business improved. On the money actually paid, it is still $110 / 1{,}400 = 7.9\%$. **Add past write-downs back** when judging the deal.

**No write-down does not mean a good deal.** The test is often run on a bundle of operations. A strong neighbor in the same bundle can cover for a weak purchase. A return can also sit below the required return while accounting judgments still support the recorded amount.

Cheap borrowing does not rescue the price either. A lender's interest rate is not the required return on the whole investment, and owners demand more as debt rises.

> [!question] Faded example: finish the reading  
> A buyer pays 900 for a business whose identifiable net assets are worth 650. It now earns NOPAT of 63 a year, with no growth, and the required return is 9%. The carrying amount is still 900.
>
> Find: (1) goodwill at purchase, (2) return on price paid, (3) the impairment, (4) the reported return after the write-down.

> [!check]- Answer & Why
>
> 1. Goodwill: $900 - 650 = 250$. It is price minus identifiable net assets.
> 2. Return on price: $63 / 900 = 7\%$, below 9%.
> 3. Recoverable amount: $63 / 0.09 = 700$, so impairment is $900 - 700 = 200$. Goodwill falls to 50.
> 4. Reported return: $63 / 700 = 9\%$. It now *appears* to meet the hurdle only because the capital figure was cut. The owners still paid 900 and earn 7% on it.

### Contrasting Cases

| Case | What happens | Reading |
| --- | --- | --- |
| **Company auction** | Six bidders value the same firm from similar information, and the most hopeful wins | Classic winner's curse risk |
| **Toll road concession** | Firms bid for the right to collect tolls for 30 years, and the boldest traffic forecast wins | Same curse, in an infrastructure deal. If traffic disappoints, pressure for a public rescue can return the loss to taxpayers |
| **Non-example: unique user** | A firm owning the only adjoining site can save costs no rival can, and pays more than others would but less than its documented value | A high bid, but **no curse**, provided the savings are real |
| **Non-example: outside shock** | A sensibly priced business is written down after an unforeseeable change in law | A real loss, but the write-down alone **does not prove** overpayment at signing |

A write-down tells you the recorded amount is no longer supported. To learn *why*, compare what was assumed at purchase with what happened.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain how bidders who are correct on average can still produce a winner who overpays. What should a bidder do when more rivals join?

> [!check]- Answer & Why  
> Estimates scatter around the true value, and the auction picks the highest bid rather than the average one. The winner is therefore likely to have the largest upward error. With more rivals, winning implies you were more optimistic than a larger crowd, so you should bid **further below** your own estimate. Raising the bid to "stay competitive" deepens the curse.

> [!question] 2. Discrimination  
> Which situation is the winner's curse?
>
> - **X:** Seven firms bid for one drilling license, each relying on its own survey, and the top bidder wins.
> - **Y:** A single buyer negotiates privately and overpays because its own sales forecast was rosy.
> - **Z:** A buyer pays more than rivals would because of a contracted cost saving only it can capture, and still pays less than the value to itself.

> [!check]- Answer & Why  
> **X.** Value is uncertain, broadly shared, and the contest selects the most optimistic estimate.
>
> **Y** is overpayment from optimism, but no contest selected an extreme guess. **Z** reflects a real difference in value between owners, so outbidding others is not evidence of error.

> [!question] 3. Novel transfer  
> A city auctions a bridge concession. Four bidders estimate the present value of toll cash, after building and running costs but before the fee paid to the city: 640, 700, 760 and 900. The highest bidder offers a fee of 850. A city adviser says: "Their model is detailed, and all traffic risk has now left the public sector."
>
> Treating the average estimate as the best guess, diagnose the deal.

> [!check]- Answer & Why
>
> - The average estimate is $(640 + 700 + 760 + 900) / 4 = 750$.
> - The winner expects a gain of $900 - 850 = 50$. On the best guess, it faces $750 - 850 = -100$.
> - The winning forecast is the outlier. A detailed model does not make it accurate, so ask which traffic assumption separates 900 from the others and compare it with past similar bridges.
> - The contract may place traffic risk on the operator on paper. But if the operator fails and the city cannot let an essential bridge close or deteriorate, the city may renegotiate or rescue. The high fee can come with a hidden public exposure.
>
> The average is an assumption, not the truth. The bidder at 900 could know something real, so the job is to find the evidence.

> [!question] 4. Spiral link: good company, good purchase?  
> A target earns 20% on its own capital of 400, with no growth. You pay 1,000. Your required return is 9% and there are no synergies. A colleague says: "A 20% business against a 9% hurdle is an obvious buy." Respond.

> [!check]- Answer & Why  
> NOPAT is $20\% \times 400 = 80$. On your money the return is $80 / 1{,}000 = 8\%$, below 9%. The business is worth $80 / 0.09 \approx 889$ to you, so you give up about 111.
>
> This is the good company bought badly. The 20% is the average return on the old capital. Your decision turns on the return on **your** new capital, which includes everything you pay.

### Retention Anchors

**Primitives**

- **Winner's curse:** when value is uncertain and broadly shared, the winning bidder tends to be the one who overestimated most.
- **Goodwill:** price paid minus identifiable net assets at fair value.
- **Impairment:** a later cut to a recorded amount that can no longer be recovered.
- **Acquisition return:** profit gained divided by everything paid, with write-downs added back.

**Causal edges**

- Scattered estimates → highest bid wins → upward error is selected → likely overpayment.
- More bidders or more uncertainty → bid further below your estimate.
- Overpayment or broken promises → low return on price → possible write-down, often much later.
- Write-down → smaller reported capital → higher reported return, with no improvement in the business.

**Refuted misconceptions**

- "Non-cash means nothing was lost." The money was spent at the deal; the write-down reports it late.
- "No write-down means the deal worked." Check the return on the price paid.
- "A precise model justifies the winning bid." Precision says nothing about whether the estimate is the outlier.
- "The concession moved all risk away from the public." A rescue can bring it back.

**Next:** *Allocating the Next Dollar*.
