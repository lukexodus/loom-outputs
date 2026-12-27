## The Balance Equation: What We Hold and Whom We Owe

### Advance Organizer

You can already store money exactly, as a whole number of minor units such as cents, and change rows safely inside database transactions. Those skills don't tell you **what a number means**.

A shop's cash drawer can hold $680 while the shop has lost money, and while some of that cash is backing a promise to someone else. This unit gives you one equation that separates **what a business holds** from **who has a claim on it**. The next unit adds a compact notation for recording these changes.

Two refreshers:

- **Minor units:** $5.00 is stored as the integer `500`, together with the currency code `USD`.
- **Rearranging:** if $a = b + c$, then $c = a - b$.

> [!question] Entry Prediction  
> Mina opens a tea shop. This week, four amounts go into her empty cash drawer:
>
> 1. $500 from her own savings.
> 2. $300 borrowed from a bank.
> 3. $50 from a customer for a tea box that Mina has not handed over yet.
> 4. $120 from selling tea that had cost the shop $70. (Assume she had already stocked that tea.)
>
> **How much has the shop earned by selling things? How much richer has the business made Mina?** Write down both numbers before reading on.

> [!check]- Answer & Why  
> The shop has earned **$120** from sales, and Mina is **$50** richer ($120 received minus $70 of tea given up).
>
> Her savings were already hers. The bank's $300 must be returned. The $50 comes with a promise to deliver tea. A drawer counts money arriving, but it does not record *why* the money arrived.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow Mina's shop

Ask these questions after every **event** (anything that changes what the shop holds or owes):

1. What changed in what we **hold**?
2. What changed in what we **owe** to others?
3. Did the **owner's share** change, and what caused it?

Four names answer them:

- An **asset** is something of value that the business controls, such as cash, goods waiting to be sold (called **stock**), or money a customer owes us.
- A **liability** is something the business is obliged to give someone else: money, goods or a service.
- **Equity** is the owner's share: what would be left of the assets after covering the liabilities, at the recorded amounts.
- **Revenue** raises equity because we **earned** it by delivering goods or a service. An **expense** lowers equity because we **used something up** to run the business.

All amounts below are in US dollars. The shop starts with nothing.

| # | Event | Cash | Stock | Total assets | Liabilities | Equity |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Mina puts in 500 | 500 | 0 | **500** | **0** | **500** |
| 2 | Bank lends 300 | 800 | 0 | **800** | **300** | **500** |
| 3 | Buy tea stock for 200 | 600 | 200 | **800** | **300** | **500** |
| 4 | Customer pays 50 in advance | 650 | 200 | **850** | **350** | **500** |
| 5 | Sell tea for 120 (it cost 70) | 770 | 130 | **900** | **350** | **550** |
| 6 | Hand over prepaid box (it cost 30) | 770 | 100 | **870** | **300** | **570** |
| 7 | Pay this month's rent, 90 | 680 | 100 | **780** | **300** | **480** |

In every row, **total assets = liabilities + equity**.

#### Why each row moves as it does

1. **Owner puts in money.** The shop holds more and owes no outsider, so equity rises. This is not revenue because nothing was sold.
2. **Loan.** Cash rises, and so does the duty to repay. Equity is unchanged.
3. **Buy stock.** Cash turns into tea. One asset goes down and another goes up. It is not yet an expense because the tea has not been used up.
4. **Advance payment.** Cash rises, and the shop now owes a tea box. That is a liability.
5. **Sale.** Two things happen. Receiving 120 is revenue (equity up 120). Giving up tea that cost 70 is an expense (equity down 70).
6. **Delivery.** The promise is now kept, so the 50 liability disappears and becomes revenue. The tea handed over is a 30 expense. **No cash moves**, yet revenue appears.
7. **Rent.** Cash leaves, and the month's use of the room is consumed. That is an expense.

The shop received $970 in total (500 + 300 + 50 + 120). Its revenue was only $170 (120 + 50), and its expenses were $190 (70 + 30 + 90). It **lost $20**, although the drawer holds $680.

#### Representational: two views of the same total

Here is the shop just after event 4.

```mermaid
flowchart LR
  subgraph HOLD["Assets: what we hold = 850"]
    C["Cash 650"]
    S["Tea stock 200"]
  end
  subgraph CLAIM["Claims on those assets = 850"]
    subgraph LI["Liabilities: owed to others = 350"]
      B["Loan owed to bank 300"]
      T["Tea owed to customer 50"]
    end
    subgraph EQ["Equity: owner's share = 500"]
      O["Mina's own money 500"]
    end
  end
  HOLD === CLAIM
```

The left side says **what** exists. The right side says **who has a claim** on it. No particular banknote belongs to the bank or to Mina: the claims are against the assets as a whole.

#### Abstract: the accounting equation

The **accounting equation** is:

$$
\text{Assets} = \text{Liabilities} + \text{Equity}
$$

Written $A = L + E$, you can solve it for any one unknown:

| Unknown | Form | After event 7 |
| --- | --- | --- |
| Assets | $A = L + E$ | $780 = 300 + 480$ |
| Liabilities | $L = A - E$ | $300 = 780 - 480$ |
| Equity | $E = A - L$ | $480 = 780 - 300$ |

Equity also has its own history, built from its causes:

```mermaid
flowchart LR
  IN["Owner puts in"] -->|raises| E["Equity"]
  R["Revenue: earned"] -->|raises| E
  X["Expense: used up"] -->|lowers| E
  OUT["Owner takes out"] -->|lowers| E
```

$$
E = \text{owner put in} - \text{owner took out} + \text{revenue} - \text{expenses}
$$

For Mina: $500 - 0 + 170 - 190 = 480$. This matches $780 - 300$.

### First-Principles Mechanism & Misconceptions

#### Why it keeps holding

The books start at $0 = 0 + 0$. A correctly recorded event changes both sides by the same amount:

$$
\Delta A = \Delta L + \Delta E
$$

Here $\Delta$ means "change in". Equal amounts added to equal totals leave them equal, so the rule survives any number of events. A rule that must stay true after every step is called an **invariant**.

#### When the check is useful

If your program *calculates* equity as `assets - liabilities`, the equation can never fail, so checking it tells you nothing. Calculate equity **from its causes**, then compare the two sides:

```python
# Every amount is a whole number of US cents.
NAMES = ["cash", "stock", "loan", "tea_owed",
         "owner_in", "owner_out", "revenue", "expense"]

def assets(b):
    return b["cash"] + b["stock"]

def liabilities(b):
    return b["loan"] + b["tea_owed"]

def equity(b):  # from causes, NOT from assets - liabilities
    return b["owner_in"] - b["owner_out"] + b["revenue"] - b["expense"]

def apply_event(books, changes):
    new = books.copy()
    for name, cents in changes.items():
        new[name] += cents
    if assets(new) != liabilities(new) + equity(new):
        raise ValueError(f"unbalanced event: {changes}")
    return new  # the whole event is accepted, or none of it

books = dict.fromkeys(NAMES, 0)
books = apply_event(books, {"cash": 50_000, "owner_in": 50_000})
books = apply_event(books, {"cash": 30_000, "loan": 30_000})
apply_event(books, {"cash": 5_000})  # raises: where did it come from?
```

This is a small model of the arithmetic, not a design for storing money.

**Boundary: balanced does not mean correct.** Record Mina's $50 advance as revenue and both sides still rise by 50. The check passes, but the books claim she earned money and owes no tea. Leaving out a whole event, or entering it twice with all its changes, also passes.

#### Misconception 1: "Any money received is income"

> [!question] Predict  
> A gym receives $1,200 on January 1 for twelve months of membership. How much revenue has it earned that day?

> [!check]- Answer & Why  
> **Refute:** none yet, assuming it has provided no service. Cash rises by 1,200 and liabilities rise by 1,200.
>
> **Repair:** ask "what have we delivered?" instead of "what arrived?" If the gym provides one of twelve equal months, $100 moves from liability to revenue. This unit counts revenue when it is earned, which accountants call the **accrual basis**. Some small businesses keep cash-based records instead, but those do not show what is still owed to customers.

#### Misconception 2: "A liability means something went wrong"

> [!question] Predict  
> A tea shop has sold many gift cards this week, so its liabilities jumped by $2,000. Is that evidence of a mistake or of trouble?

> [!check]- Answer & Why  
> **Refute:** no. The shop received $2,000 and now owes $2,000 of tea. These are ordinary sales in advance.
>
> **Repair:** a liability is a **promise to keep**. A wallet app's customer balances are liabilities too: the app owes that money to its users. Trouble means being unable to meet the promises. If assets are 200 and liabilities are 350, equity is $200 - 350 = -150$. The equation still holds, and the negative equity is a serious warning.

#### Two shortcuts that fail

- **"One `balance` column is enough."** A single figure of 680 cannot say how much is owed or why it changed. If code reads it, adds in the program and writes it back, concurrent sessions under READ COMMITTED can also cause a lost update. Adding inside the `UPDATE` statement avoids that particular failure, but the number still lacks its explanation.
- **"Floating-point is close enough."** The equation requires exact equality. In binary floating-point, `0.1 + 0.2 == 0.3` is false. In integer cents, `10 + 20 == 30` is true. Never use floating-point types for currency amounts.

### Contrasting Cases

#### Same $100 arriving, different meanings

| Why it arrived | Assets | Liabilities | Equity | Revenue today? |
| --- | --- | --- | --- | --- |
| Repair finished and paid today | cash +100 | 0 | +100 | **Yes** |
| Customer pays before the repair | cash +100 | +100 | 0 | No |
| Bank loan | cash +100 | +100 | 0 | No |
| Owner adds savings | cash +100 | 0 | +100 | No |
| Customer pays for last month's repair | cash +100, owed to us −100 | 0 | 0 | No, counted last month |

The first and fourth rows have the same totals. Only the **cause** separates revenue from the owner's own money.

**Non-example:** a customer says, "I'll probably order $100 of tea next month." Nothing has been paid, delivered or firmly promised. Record no asset, liability or revenue.

#### Faded example: Rui's bike repair shop

Rui starts with cash 400, parts 150, a loan of 100 and equity of 450. Check: $550 = 100 + 450$.

> [!question] Complete the missing steps
>
| Event | Assets | Liabilities | Equity |
| --- | --- | --- | --- |
| A. Customer pays 80 in advance | cash +80 → **630** | +80 → **180** | unchanged → **450** |
| B. Another repair: paid 60 cash, uses a part that cost 25 | cash +60, parts −25 → **?** | **?** | **?** |
| C. Rui takes 50 home | **?** | **?** | **?** |

> [!check]- Answer & Why
>
| Event | Assets | Liabilities | Equity | Check |
| --- | --- | --- | --- | --- |
| B | 665 | 180 | 485 | $665 = 180 + 485$ |
| C | 615 | 180 | 435 | $615 = 180 + 435$ |
>
> In B, revenue of 60 and an expense of 25 raise equity by 35. The advance from A is untouched because this is another job. In C, cash and equity both fall by 50. It is **not an expense**: nothing was used up to run the shop, and the owner took out part of his share.

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why does $A = L + E$ survive every correctly recorded event? Why is a check useless if equity is computed as $A - L$?

> [!check]- Answer & Why  
> The books start equal, and each correct event changes $A$ by the same amount as $L + E$. If $E$ is defined in code as $A - L$, the check becomes $A = L + (A - L)$, which is always true. Equity must be tracked from its causes for the comparison to detect anything.

> [!question] 2. Discrimination  
> For each event, say what changes and whether there is revenue or an expense.
>
> - (a) Buy a $40 box of cups, still unused, for cash.
> - (b) Use up those cups serving customers.
> - (c) Repay $100 of loan principal (the amount borrowed).

> [!check]- Answer & Why
>
> - (a) Cash −40, stock of cups +40. No expense yet, because one asset became another.
> - (b) Stock −40, equity −40. This is an expense, because the cups are used up. Any sale is recorded as revenue separately.
> - (c) Cash −100, liability −100. No expense, because you are returning what you owed. (Interest would be a separate matter.)

> [!question] 3. Novel transfer  
> A tutoring app starts with nothing.
>
> 1. The founder puts in $1,000.
> 2. Students pay $400 for lesson packs in advance.
> 3. Lessons worth $150 of those packs are delivered.
> 4. The app pays tutors $100 for those lessons.
> 5. It refunds $50 of an unused pack.
>
> Find the final assets and liabilities, **solve** for equity, then verify equity from its causes.

> [!check]- Answer & Why
>
> - Cash: $1000 + 400 - 100 - 50 = 1250$.
> - Liabilities: $400 - 150 - 50 = 200$ in lessons still owed.
> - Equity: $E = A - L = 1250 - 200 = 1050$.
> - From causes: $1000 + 150 - 100 = 1050$.
>
> The refund lowers cash and the amount owed equally. It is not an expense, because that lesson was never counted as revenue.

> [!question] 4. Spiral link: minor units  
> A program adds `500` (USD cents) to `500` (Japanese yen, which has currency exponent 0) and reports total assets of `1000`. Both values are exact integers. What is wrong?

> [!check]- Answer & Why  
> The first is $5.00 and the second is ¥500. Their sum has no currency, so `1000` means nothing. Integers give exact arithmetic but do not make unlike units addable. Keep each amount with its currency code, and check the equation **separately for each currency** in this model.

### Retention Anchors

**Primitives**

- **Asset:** what we hold or are owed.
- **Liability:** what we are obliged to give others.
- **Equity:** the owner's share, $A - L$.
- **Revenue:** equity raised by earning.
- **Expense:** equity lowered by using something up.

**Causal links**

- Advance payment → cash up, liability up.
- Delivery of that promise → liability down, revenue up, plus an expense for any goods used.
- Buying stock → one asset becomes another. Using it → expense.
- Every correct event → $\Delta A = \Delta L + \Delta E$.

**Refuted**

- "Money in means income." Ask why it arrived and what has been delivered.
- "A liability means failure." It is an obligation, often a normal one.
- "Balanced means correct." A misclassified event can balance perfectly.
