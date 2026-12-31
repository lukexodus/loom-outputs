## Currency and Cash Timing

### Advance Organizer

**Where you are.** You can already build a landed cost per unit: the price plus the costs of getting one unit to your door. This unit adds two things a price quote can hide: **which money the price is set in** and **when your cash leaves**.

**Two refreshers.**

- *Percentages, Time, and Tied-Up Money:* the cost of money for part of a year is amount × annual rate × days ÷ 365.
- *Money on the Water:* cash locked in goods you cannot yet use or sell has a cost for every day it stays locked.

**Problem solved.** You will be able to say why two orders with the same quoted price can have different true costs.

**Assumptions used throughout.** You are a US buyer counting in US dollars, a year has 365 days, and money costs you 10% a year. All prices and exchange rates are invented to keep the arithmetic clear.

> [!question] Entry Prediction  
> You buy chips priced at €10.00 each. Today €1 costs $1.10, so the price feels like $11.00.
>
> The supplier offers to bill you $11.00 instead, adds a clause allowing "currency adjustments," and asks for 30% of the money with the order. Until now you paid everything after shipment.
>
> Commit to two answers. (a) Is your currency risk gone? (b) If exchange rates never move, is your true cost lower, the same, or higher?

> [!check]- Answer & Why  
> **(a) Not necessarily.** The bill is in dollars, but the clause can change *how many* dollars when the euro moves.
>
> **(b) Higher.** Part of your cash now leaves earlier. Those extra days cost money even though $11.00 never changes.

### Concrete-to-Abstract Model

#### Case: the price stayed still, the cost moved

A maker of ship navigation equipment orders 10,000 controller chips at €10.00 each, a total of €100,000.

- **Day 0:** order placed. €1 = $1.10.
- **Day 60:** chips are loaded on the ship.
- **Day 90:** chips arrive, and payment is due ("30 days after shipment"). €1 = $1.21.

An **exchange rate** is the price of one currency in another. The buyer budgeted $110,000 but needs $121,000 to buy €100,000. The quote never changed, yet each chip went from $11.00 to $12.10.

This is **exchange-rate exposure**: the amount you stand to gain or lose because a rate can move between *agreeing a price* and *converting your money*.

$$
\text{Change in dollar cost} = \text{euros still unconverted} \times (\text{new rate} - \text{old rate})
$$

Here that is $100{,}000 \times (1.21 - 1.10) = 11{,}000$ dollars. If the rate had fallen to 1.045, you would have *saved* $5,500. Exposure cuts both ways.

#### Payment timing is a loan

**Payment terms** say when you must pay. Whoever pays before getting the benefit is financing the other side. This is **payment terms as hidden financing**.

Chip buyers met this sharply during the 2020–2023 shortage, when some chipmakers asked customers to prepay to reserve factory capacity.

Hold the rate at 1.10 and compare:

- **Terms A:** pay 100% on day 90.
- **Terms B:** pay a 30% **deposit** (a part payment in advance) on day 0 and the other 70% on day 60.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 230" role="img" style="max-width:100%;height:auto" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>Two payment schedules on one time axis (svg_diagram)</title>  
<text x="10" y="55" font-weight="bold">Terms A</text>  
<circle cx="550" cy="50" r="6" />  
<text x="538" y="55" text-anchor="end">pay USD 110,000 on day 90</text>  
<text x="10" y="120" font-weight="bold">Terms B</text>  
<line x1="150" y1="115" x2="550" y2="115" stroke="currentColor" stroke-width="6" opacity="0.45" />  
<circle cx="150" cy="115" r="6" />  
<text x="158" y="103">USD 33,000 leaves 90 days early</text>  
<line x1="417" y1="150" x2="550" y2="150" stroke="currentColor" stroke-width="6" opacity="0.45" />  
<circle cx="417" cy="150" r="6" />  
<text x="405" y="155" text-anchor="end">USD 77,000 leaves 30 days early</text>  
<line x1="150" y1="185" x2="550" y2="185" stroke="currentColor" stroke-width="1.5" />  
<line x1="150" y1="179" x2="150" y2="191" stroke="currentColor" />  
<line x1="417" y1="179" x2="417" y2="191" stroke="currentColor" />  
<line x1="550" y1="179" x2="550" y2="191" stroke="currentColor" />  
<text x="150" y="210" text-anchor="middle">Day 0: order</text>  
<text x="417" y="210" text-anchor="middle">Day 60: ship</text>  
<text x="550" y="210" text-anchor="middle">Day 90: arrive</text>  
</svg>

To compare fairly, measure both on the same day (day 90) and charge for every day a payment left before it:

$$
33{,}000 \times 0.10 \times \frac{90}{365} = 813.70
$$

$$
77{,}000 \times 0.10 \times \frac{30}{365} = 632.88
$$

Terms B costs **$1,446.58 more**, about $0.14 per chip, at the same quoted price. No invoice line shows it.

#### Payment date and risk are separate

Suppose the sale is FOB and the ship sinks on day 70, under Terms A. You have not paid yet, but risk passed to you when the chips went on board. **You still owe the price.** Your protection is your cargo insurance, plus whatever limited amount the carrier owes. An Incoterms rule moves risk; payment terms move cash.

A delay also matters differently depending on what triggers payment. Say a ship is rerouted and arrives 14 days late:

| Payment is due | What the delay does to you |
| --- | --- |
| 30 days after **shipment** | You still pay on time, so your cash waits longer for the goods |
| 30 days after **arrival** | Payment slides later, so an unpaid foreign-currency bill stays exposed longer |

#### The clause that moves the price

A **price-adjustment clause** is a contract sentence that changes the price when a named outside number moves. That number might be an exchange rate, a metal price, or ship fuel (ocean carriers' fuel surcharges work on this idea).

Example: the chips are billed at $11.00, with a base rate of 1.10. "If the euro rate on the invoice date differs from the base by more than 3%, the price moves by the part *beyond* 3%, up or down."

| Rate on invoice date | Move from 1.10 | Adjustment | Price per chip |
| --- | --- | --- | --- |
| 1.12 | +1.8% | none | $11.00 |
| 1.21 | +10% | +7% | $11.77 |
| 0.99 | −10% | −7% | $10.23 |

To read any clause, find four things: the **named number**, the **base value**, the **trigger**, and the **share passed on** (including whether it works in both directions).

#### The structure underneath

```mermaid
flowchart LR
    Q["Quoted price"] --> B["Amount billed"]
    N["Named outside number moves"] --> C["Price-adjustment clause"]
    C --> B
    B --> H["Dollars paid"]
    R["Rate on conversion day, if billed in foreign currency"] --> H
    H --> T["True cost"]
    H --> M["Cost of money for days paid early"]
    D["Payment dates"] --> M
    M --> T
```

**The invariant** (the rule that holds in every case). For each payment:

$$
\text{cost} = \text{amount billed} \times \text{rate that day} \times \left(1 + 0.10 \times \frac{\text{days early}}{365}\right)
$$

Then add the payments. If the bill is in dollars, the rate is simply 1. This covers the price portion only, so your other landed-cost lines still apply. Count each day of tied-up cash once: do not charge it here and again as money on the water.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the euro rises

Same order of €100,000. Rates are 1.10 on day 0, 1.16 on day 60, and 1.21 on day 90. Which terms turn out cheaper?

**Step 1: Convert each payment on the day it is made.** *Why:* that day's rate fixes the dollars you give up.

- A: $100{,}000 \times 1.21 = 121{,}000$
- B deposit: $30{,}000 \times 1.10 = 33{,}000$
- B balance: $70{,}000 \times 1.16 = 81{,}200$

**Step 2: Charge for early cash, measured to day 90.** *Why:* dollars paid on different days are not equally costly.

- A: zero days early, so no charge.
- B: $813.70 + \left(81{,}200 \times 0.10 \times \frac{30}{365}\right) = 813.70 + 667.40 = 1{,}481.10$

**Step 3: Add.**

- A: **$121,000**
- B: $33{,}000 + 81{,}200 + 1{,}481.10$ = **$115,681.10**

**Step 4: Explain the cause.** B is $5,318.90 cheaper *on this path*. Paying early converted money before the euro climbed. The financing cost was real but smaller than the currency effect.

> [!question] Faded step: the euro falls  
> Rates are now 1.10 on day 0, 1.06 on day 60, and 1.045 on day 90.
>
> Step 1 is started for you: A pays $100{,}000 \times 1.045 = 104{,}500$, and B's deposit is still $33,000.
>
> Finish B's balance, its financing charge, and both totals. Then say why the winner changed.

> [!check]- Answer & Why
>
> - B balance: $70{,}000 \times 1.06 = 74{,}200$
> - Financing: $813.70 + \left(74{,}200 \times 0.10 \times \frac{30}{365}\right) = 813.70 + 609.86 = 1{,}423.56$
> - B total: **$108,623.56**, against A at **$104,500**
>
> A is now $4,123.56 cheaper. B converted early, so it missed the cheaper euro *and* paid to finance the early cash. A deposit narrows exposure on that portion; it does not guarantee a saving. You would not know the direction on day 0.

#### Misconception repair

**"If I am billed in my own currency, I have no currency risk."**

It is tempting because the number on the invoice looks fixed. It can still move in two ways:

- A **clause** can reset it during the contract, as in the $11.77 row above.
- A **new quote** for your next order can reflect the new rate, even with no clause.

A supplier who carries the risk may also build a cushion into the price. The better question is: *Who absorbs a rate move, for how long, and above what trigger?*

This also reaches below your direct supplier. Suppose you use two chip suppliers in different countries, but both buy wafers (the silicon discs chips are cut from) priced in Japanese yen and both pass yen changes to you. A rise in the yen can raise both prices together. Two suppliers have not removed that shared dependence. A domestic supplier can carry the same link through its imported materials, so moving production home does not by itself remove the risk.

**"Payment terms are just an accounting detail."**

It is tempting because the total on the invoice is identical. But cash paid early has to be borrowed or taken from another use, which cost $1,446.58 in the fixed-rate comparison. A deposit can also be lost if the supplier fails before shipping.

So the lower unit price is not automatically the lower true cost. Check currency, clause, and dates before ranking quotes.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Your supplier bills in dollars, has no adjustment clause, and keeps the price unchanged. It now wants a 30% deposit with the order instead of payment after shipment. In two or three sentences, explain what changes and why.

> [!check]- Answer & Why  
> The invoice total is the same, but 30% of your cash leaves earlier. You lose the use of that money, or pay to borrow it, for the extra days, so true cost rises. You also now have money at risk if the supplier fails before delivering.

> [!question] 2. Transfer: a "bring it home" proposal  
> You need 20,000 sensor chips. Both suppliers bill in dollars.
>
|  | Overseas | Domestic |
| --- | --- | --- |
| Quoted price | $5.00 | $5.15 |
| Payment | 100% on day 0 | 100% on day 90 |
| Clause | none | Yen rises above 5%: price rises by the excess |
>
> A manager says, "Domestic costs a bit more, but it removes our currency risk."
>
> Using day 90 as the comparison day and 10% a year:
>
> 1. Which is cheaper if the yen does not move?
> 2. What if the yen rises 9% before the domestic invoice is set?
> 3. Judge the manager's claim, and name one risk your numbers leave out.

> [!check]- Answer & Why  
> **1. Overseas, narrowly.**
>
> - Overseas: $100{,}000 \times \left(1 + 0.10 \times \frac{90}{365}\right) = 102{,}465.75$
> - Domestic: $20{,}000 \times 5.15 = 103{,}000$
>
> Early payment shrinks a $3,000 quoted gap to $534.25.
>
> **2. Overseas, by much more.** The excess over the trigger is 9% − 5% = 4%. The domestic price becomes $5.15 \times 1.04 = 5.356$, a total of **$107,120**. That is $4,654.25 more than overseas.
>
> **3. The claim is false.** Domestic billing in dollars still passes yen risk to you through the clause. The overseas price for *this order* is fixed and paid, though its next quote could change.
>
> **Left out:** losing the $100,000 prepayment if the overseas supplier fails. If that happened in 1 of every 50 such orders with nothing recovered, the expected cost would be $2,000. That would make overseas $104,465.75, dearer than domestic when the yen is flat. Other fair answers include differences in duty, freight, or disruption risk.

### Retention Anchors

**Core primitives**

- **Exchange-rate exposure:** what can change in your cost because a rate moves before money is converted.
- **Payment terms as hidden financing:** whoever pays earlier carries the cost of money.
- **Price-adjustment clause:** a named number, a base, a trigger, and a share passed on.

**Causal edges**

- Foreign-currency bill + rate move before conversion → different home-currency cost.
- Earlier payment → more days of tied-up cash → higher true cost.
- Outside number passes the trigger → billed price changes, even in your own currency.
- Delay → longer cash wait or longer exposure, depending on what triggers payment.

**Boundary conditions**

- Currency moves can help or hurt.
- A deposit can turn out cheaper if the foreign currency later rises enough.
- A fixed home-currency price protects only for the order or period it covers.
- Payment terms do not decide when risk of loss passes.

**Link back to Money on the Water:** the money clock starts when your cash leaves, which may be before the goods exist or after they arrive.
