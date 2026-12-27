## Balance Sheet: Who Has a Claim on What

### Advance Organizer

A bakery reports a profit for December. On 2 January its owner must pay the flour supplier and the bank. Can she?

The profit figure cannot answer that. It describes a span of time and leaves out what the business **holds** and **owes** on a particular day. The statement that shows this is the **balance sheet**, a dated list of what a business has and who has a claim on it.

| Statement | Question it answers | Time shape |
| --- | --- | --- |
| Income statement | Did we earn more than we used up? | Over a period (flow) |
| **Balance sheet (this unit)** | What do we have, and who has a claim on it? | At one instant (stock) |
| Cash-flow statement (next) | Where did money move? | Over a period (flow) |

Quick refreshers:

- **Owned, owed, left over (ch00.it02):** an asset is something useful the business owns or controls, a liability is something it owes, and equity is the owner's leftover claim.
- **Snapshots and spans (ch00.it03):** a stock is a balance at an instant, and a flow is activity over a period.
- **The anomaly (ch01.it01):** a profitable wholesaler can still run out of cash because of timing gaps.
- **Labeled tables:** read each amount against both its row label and its column heading.

> [!question] Entry Prediction  
> A bakery has $60,000 of assets and owes $35,000. Its cash is $8,000. Within the next year it must pay $11,000.
>
> 1. What is the owner's claim?
> 2. Can the owner's claim be used to pay the bills?

> [!check]- Answer & Why
>
> 1. The claim is $60,000 − $35,000 = **$25,000**.
> 2. **No.** Equity is a claim on the assets as a whole. It is not a pile of money. Bills are paid with cash, and $8,000 is less than $11,000. The bakery needs more cash to arrive before the due dates, for example from customers paying what they owe.

---

### Intuition to Formalism

#### Concrete: walk through the bakery

It is closing time on **31 December**. Dana owns Crumb & Co. Here is what you find.

- Ovens and mixers that the bakery bought for $45,000.
- Flour, sugar and butter on the shelf, costing $4,000.
- $8,000 of cash, in the drawer and the bakery's bank account.
- A café's signed **IOU** (a promise to pay later) for $3,000 of bread already delivered, due in 30 days.
- A $5,000 bill from the flour supplier, due in three weeks.
- A $30,000 bank loan. $6,000 must be repaid within 12 months and $24,000 after that.
- Dana put in $18,000 of her own money. A further $7,000 of profit has stayed in the shop, and she has taken nothing out.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![A bakery cutaway labels ovens, flour, cash and a customer IOU as assets. A separate board labels a supplier bill, bank loan and owner's stake as claims, bracketed to the whole room.](Attachments/ch01_it03_v1.jpg)
*One room, two views: what the bakery has, and who has a claim on it.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

Look at the **asset** labels: ovens, flour, cash and customer IOU. These answer "what does the bakery have?" The IOU counts because the café's promise is useful to the bakery, even though it is not yet money.

The **claim** labels (supplier bill, bank loan, owner's stake) answer "who funded all this, and who is owed?" No claim tag points at one object. The bank does not own "the left-hand oven" on this sheet. The supplier's $5,000 also need not match the $4,000 of flour still on the shelf, since some flour has already been baked.

#### Representational: the same facts in two columns

| What the bakery has | Amount | Who has a claim on it | Amount |
| --- | --- | --- | --- |
| **Current assets** |  | **Current liabilities** |  |
| Cash | $8,000 | Owed to flour supplier | $5,000 |
| Customer IOUs | $3,000 | Loan due within 12 months | $6,000 |
| Flour, sugar, butter | $4,000 | *Subtotal* | *$11,000* |
| *Subtotal* | *$15,000* | **Long-term liabilities** |  |
| **Long-term assets** |  | Loan due after 12 months | $24,000 |
| Ovens and mixers | $45,000 | **Owner's equity** | $25,000 |
| **Total assets** | **$60,000** | **Total liabilities + equity** | **$60,000** |

```mermaid
flowchart LR
  subgraph F["Who has a claim"]
    S["Flour supplier: 5,000"]
    B["Bank: 30,000"]
    D["Dana, owner: 25,000"]
  end
  P(("One pool: 60,000"))
  subgraph R["What form it takes"]
    C["Cash: 8,000"]
    I["Customer IOUs: 3,000"]
    FL["Food supplies: 4,000"]
    O["Ovens and mixers: 45,000"]
  end
  S --> P
  B --> P
  D --> P
  P --> C
  P --> I
  P --> FL
  P --> O
```

#### Abstract: the invariant rule

The **accounting identity** is an equation that holds on every balance sheet because of how its parts are defined:

$$
\text{Assets} = \text{Liabilities} + \text{Equity}
$$

You already know equity as the leftover: $\text{Equity} = \text{Assets} - \text{Liabilities}$. Add liabilities to both sides and you get the identity.

The second idea is **current versus long-term**, which sorts items by timing. The usual line is 12 months from the balance sheet date.

- A **current asset** is expected to become cash or be used up within that time.
- A **current liability** falls due within that time.
- Everything else is **long-term**.

One boundary case: if a business's normal cycle from buying materials to collecting cash is longer than a year (ageing whisky, say), it uses that longer cycle.

---

### Worked Example: building the sheet

**Step 1. Fix the date: 31 December.**  
*Why:* every line is a stock. Mixing Monday's cash with Friday's debts would describe a moment that never existed.

**Step 2. List the assets.**  
Cash $8,000, IOUs $3,000, food supplies $4,000, ovens and mixers $45,000, for a total of $60,000.  
*Why:* each is useful to the business and owned or controlled by it. Dana's skilled head baker is valuable, but the business does not own people, so the baker is not listed.

**Step 3. Sort them by timing.**  
Cash, IOUs and food supplies are current ($15,000). Ovens are long-term ($45,000).  
*Why:* the ovens are there to be used for years, not turned into cash this year.

**Step 4. List what is owed to outsiders, splitting by due date.**  
Supplier $5,000 and loan $6,000 are current ($11,000). The other $24,000 of the loan is long-term.  
*Why:* one loan can occupy two lines, because the sheet asks **when** each part must be paid.

**Step 5. Compute equity.**  
$60,000 − ($11,000 + $24,000) = **$25,000**.  
*Why:* lenders and suppliers are owed set amounts, and the owner keeps what is left.

**Step 6. Cross-check against the funding story.**  
$18,000 put in + $7,000 profit kept = $25,000. ✓  
*Why:* this uses different information from Step 5. A mismatch would mean that something was omitted or recorded wrongly.

### Faded Example: your turn

Pier Street Bagels, at close on 31 March: cash $4,000; café IOUs due in two weeks $2,000; flour and toppings $1,000; ovens $23,000; supplier bill due next month $3,000; bank loan $15,000, of which $5,000 is due within 12 months. The owner put in $10,000 and has taken nothing out.

Step 1 is done for you: the date is 31 March. Step 2 is too: total assets are $30,000.

> [!question] Complete steps 3 to 6  
> Find current assets, current liabilities, long-term liabilities and equity. Then work out how much profit has stayed in the business.

> [!check]- Answer & Why
>
> - **Current assets:** $4,000 + $2,000 + $1,000 = $7,000. The ovens ($23,000) are long-term.
> - **Current liabilities:** $3,000 + $5,000 = $8,000, because both fall due within a year.
> - **Long-term liabilities:** $15,000 − $5,000 = $10,000.
> - **Equity:** $30,000 − $18,000 = $12,000.
> - **Profit kept:** $12,000 − $10,000 = $2,000. With nothing taken out, the owner's claim above what she put in came from profit left in the business.
>
> **Flag:** $8,000 falls due within the year against $7,000 of current assets. This calls for a closer look at when money will arrive. It does not prove that the shop will fail.

---

### First-Principles Mechanism & Misconceptions

**Why the two sides match.** Equity is whatever remains after liabilities. The two sides therefore cannot differ when the sheet is put together consistently. In funding terms, every dollar of resources is matched by someone's claim: a supplier who let you pay later, a lender, or the owner (through money put in or profit left in).

**What matching cannot catch.** Suppose Dana's food supplies are really worth $3,000 but are listed at $4,000. Assets are overstated by $1,000, so the leftover equity is overstated by $1,000, and the sheet **still balances**. Keep this in mind when you later hunt for accounting red flags.

**Boundary case: negative equity.** If liabilities exceed assets, equity is below zero. The identity still holds.

#### Misconception 1: "It balances, so the company is healthy"

> [!question] Predict  
> Shop X has $20,000 of assets and owes $26,000. Can its balance sheet balance? Is the shop in good shape?

> [!check]- Answer & Why  
> **It balances.** Equity is $20,000 − $26,000 = ($6,000), and $26,000 + ($6,000) = $20,000.
>
> **Refute:** outsiders' claims exceed everything listed, yet the arithmetic is perfect.
>
> **Repair:** balancing tells you the sheet is arithmetically consistent. To judge health, ask what falls due, when, and what can turn into cash by then. Negative equity alone does not mean the shop closes tomorrow, but it is a serious thing to explain.

#### Misconception 2: "Equity is what the business could be sold for"

> [!question] Predict  
> Dana's equity is $25,000. If she sells or closes the bakery, will she receive $25,000?

> [!check]- Answer & Why  
> **The sheet cannot tell you.**
>
> - A buyer might pay her **more**, say $40,000 for her stake, because of loyal regulars and a good location. Neither appears as an asset on this sheet.
> - In a rushed closure she might get **nothing**. Assume the ovens fetch only $20,000, the food supplies $1,000, and the IOUs are paid in full. That gives $8,000 + $3,000 + $1,000 + $20,000 = $32,000, which is less than the $35,000 owed.
>
> **Repair:** equity is the leftover **according to the recorded amounts**. The oven line comes from the past purchase price, not from a buyer's offer today. A sale price is whatever a buyer and seller agree on.

---

### Contrasting Cases

#### Same totals, different pressure

Both bakeries have $60,000 of assets, $35,000 of liabilities and $25,000 of equity.

| At 31 December | Crumb & Co. | Oat & Rye |
| --- | --- | --- |
| Cash | $8,000 | $1,000 |
| Customer IOUs | $3,000 | $2,000 |
| Food supplies | $4,000 | $2,000 |
| Ovens and mixers | $45,000 | $55,000 |
| Due within 12 months | $11,000 | $20,000 |
| Due later | $24,000 | $15,000 |

> [!question] Which needs urgent attention, and would a higher December net profit at Oat & Rye settle the worry?

> [!check]- Answer & Why  
> **Oat & Rye.** It has $5,000 of current assets against $20,000 due within the year, a gap of $15,000. Crumb has $15,000 against $11,000.
>
> **A higher profit would not settle it.** Net profit is not the same as cash available on a due date. Customers may not have paid yet, or the money may already have been spent. Oat & Rye could still cover the gap with cash from future sales or new funding, so ask for the due dates and the expected cash arrivals.

#### Non-example: a list that is not a balance sheet

| Balance sheet lines | Not balance sheet lines |
| --- | --- |
| Cash on 31 December: $8,000 | Bread sales during December |
| Loan still owed on 31 December: $30,000 | Interest cost for December |
| Food supplies held on 31 December: $4,000 | Dana's family car, used privately |

The first two items on the right are flows, so they cover a span. The car belongs to Dana personally and not to the bakery.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without using the word "balance", explain to a friend why assets must equal liabilities plus equity.

> [!check]- Answer & Why  
> Equity is defined as what is left of the assets after subtracting what is owed. Adding the amounts owed back to that leftover must return the total assets. Put another way, every resource is covered by someone's claim, either an outsider's or the owner's. The reason is definitional, so it says nothing about whether the business is doing well.

> [!question] 2. Discrimination  
> Classify each as current asset, long-term asset, current liability, long-term liability, or not on the balance sheet.  
> a) Loan payment due in 8 months  
> b) Loan payment due in 3 years  
> c) Money a café owes you, due in 2 weeks  
> d) An oven you own and will use for years  
> e) Total sales for December

> [!check]- Answer & Why  
> a) **Current liability:** you owe it, and it is due within 12 months.  
> b) **Long-term liability:** you owe it, but it is due later.  
> c) **Current asset:** it is owed **to** you and should become cash soon.  
> d) **Long-term asset:** you use it over several years.  
> e) **Not on the balance sheet:** it is a flow over a period.

> [!question] 3. Novel transfer  
> A bike repair shop on 30 June has: cash $2,500; spare parts $6,500; tools and stands $14,000; $1,000 owed to it by a courier firm, due in 15 days. It owes a parts wholesaler $7,000, due in 30 days. It owes the owner's aunt $9,000, with $3,000 due in six months and $6,000 in three years. The shop has a 4.9-star rating.
>
> Build the totals. A friend says, "Current assets equal current debts, so it is safe." Evaluate that.

> [!check]- Answer & Why
>
| Assets | Amount | Claims | Amount |
| --- | --- | --- | --- |
| Current (cash, parts, courier) | $10,000 | Current ($7,000 + $3,000) | $10,000 |
| Long-term (tools and stands) | $14,000 | Long-term (aunt) | $6,000 |
|  |  | Equity | $8,000 |
| **Total** | **$24,000** | **Total** | **$24,000** |
>
> The rating is not listed as an asset.
>
> **The friend is too confident.** Most of the current assets are spare parts, which cannot pay a bill until they are used in paid work or sold. Cash plus the courier's money is only $3,500, while $7,000 is due in 30 days. "Within a year" also hides the order of dates. The shop may manage through new repair income, but the sheet does not show that it will.

> [!question] 4. Spiral link: spans into snapshots  
> Crumb had $6,000 of cash on 1 December. During December, $14,000 came in and $12,000 went out. December net profit was $3,000. Which figure goes in the 31 December cash line? Why is it not profit?

> [!check]- Answer & Why  
> Use the roll-forward: $6,000 + $14,000 − $12,000 = **$8,000**.
>
> The $14,000 and $12,000 are flows, and $8,000 is the stock left at the end. Cash rose by $2,000 while profit was $3,000. Profit measures value earned minus value used up, and cash records money moving. Their timing can differ.

---

### Retention Anchors

**Primitives**

- **Balance sheet:** a dated snapshot of resources and the claims on them.
- **Identity:** $\text{Assets} = \text{Liabilities} + \text{Equity}$.
- **Current:** turns into cash, gets used up, or falls due within 12 months (or a longer normal business cycle).

**Causal edges**

- Equity is the leftover → the two sides must match.
- Current debts exceed available resources → investigate the due dates and incoming cash.
- An asset is overstated → equity is overstated, and the sheet still balances.
- Flows during a period → change the stocks shown at its end.

**Refuted misconceptions**

- ✗ "It balances, so it is healthy." → Balancing shows consistency. Health depends on amounts and timing.
- ✗ "Equity is the sale price." → Equity comes from recorded amounts. A price comes from an agreement.
- ✗ "It made a profit, so it can pay." → Bills need cash on the due date.

**Next:** the cash-flow statement traces how the cash line got from its opening figure to its closing one.
