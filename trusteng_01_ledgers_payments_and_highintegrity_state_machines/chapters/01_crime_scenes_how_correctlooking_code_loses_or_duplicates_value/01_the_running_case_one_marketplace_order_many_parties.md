## The Running Case: One Marketplace Order, Many Parties

> Ana buys a lamp for $100.00 from Ben, who sells through an online marketplace. A payment provider collects Ana's money, keeps a $3.20 fee, and later sends the rest to the marketplace's bank account. Ben ships the lamp. After Ana receives it, the marketplace pays Ben the price minus its 10% commission.

| Term | Plain meaning |
| --- | --- |
| **Marketplace** (or platform) | The business whose software you are writing |
| **Payment provider** | An outside company that collects money from buyers for you |
| **Commission** | The marketplace's cut of a sale |
| **Fee** | What the provider charges for its service |
| **Payout** | Money actually being sent to someone |

This example uses US dollars (USD), stored as whole cents. The fee is made up, the marketplace bears it, and Ben counts as owed as soon as Ana's payment succeeds. We also count the commission as earned at that moment. Real contracts and accounting rules may decide these differently.

Assume that sign-in and permissions already work, so everyone is who they claim to be. This course keeps that boundary fixed and studies what happens to the value.

### Advance Organizer

In *Money as a Count of Minor Units*, you learned to store $100.00 as the integer `10000` paired with `USD`. In *The Balance Equation*, you separated what we hold from whom we owe. This unit applies both to a chain of people and companies.

The problem it solves: before you can protect money in code, you must be able to say **where it is, who is owed it, and what must never stop being true**. Later units show how software breaks those statements and how to defend them.

You will learn three ideas:

1. **Multi-party value flow:** how value and debts move among several parties over time.
2. **Records versus real money:** your database describes money that is held and moved elsewhere.
3. **Value-integrity invariant:** a rule about value that must stay true whatever happens. (An *invariant* is something that does not change.)

> [!question] Entry Prediction  
> Ana's payment has just succeeded. The provider has not yet sent anything to the marketplace.
>
> 1. How much of Ana's $100.00 is in the marketplace's bank account?
> 2. How much of it will end up being the marketplace's own money?
>
> Write down both numbers before reading on.

> [!check]- Answer & Why
>
> 1. **$0.00.** The provider still has the money. The marketplace only has a claim on the provider.
> 2. **$6.80.** The commission is $10.00, and the $3.20 fee comes out of it.
>
> If you answered $100.00 to the first, you treated "payment succeeded" as "money arrived". These are separate events.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: follow the money

```mermaid
sequenceDiagram
    participant A as Ana (buyer)
    participant P as Payment provider
    participant M as Marketplace bank account
    participant B as Ben (seller)
    A->>P: pays USD 100.00
    Note over P: Keeps 3.20, owes marketplace 96.80
    P->>M: later sends 96.80
    B->>A: delivers lamp (goods, not money)
    M->>B: after delivery sends 90.00
    Note over M: 6.80 remains
```

This is a **multi-party value flow**. Money moves in some steps, while in others only an obligation (who owes what) changes.

#### Representational: who owes whom at each moment

| Moment | Who owes whom | Marketplace holds, or is owed | Marketplace owes | Marketplace's own |
| --- | --- | --- | --- | --- |
| 0. Order placed | Nothing to record yet: Ana and Ben have only agreed | $0.00 | $0.00 | $0.00 |
| 1. Payment succeeds | Provider owes us $96.80. We owe Ben $90.00. Ben owes Ana a lamp. | $96.80 | $90.00 | $6.80 |
| 2. Provider pays us | We still owe Ben $90.00 | $96.80 | $90.00 | $6.80 |
| 3. Lamp delivered, Ben paid | No one owes anything on this order | $6.80 | $0.00 | $6.80 |

Look at moment 2. The totals are unchanged, but the $96.80 turned from a *promise by the provider* into *cash in our bank*. Only the second can be used to pay Ben from that account.

#### Worked example: the same order in signed entries

Recall the convention: debit is positive and credit is negative. All numbers are US cents.

| Account | 1. Payment succeeds | 2. Provider pays us | 3. We pay Ben | Final |
| --- | --- | --- | --- | --- |
| Our bank (asset) |  | +9,680 | −9,000 | +680 |
| Provider owes us (asset) | +9,680 | −9,680 |  | 0 |
| Provider fee (expense) | +320 |  |  | +320 |
| We owe Ben (liability) | −9,000 |  | +9,000 | 0 |
| Commission (revenue) |  |  |  |  |
| ↳ commission earned | −1,000 |  |  | −1,000 |
| **Column total** | **0** | **0** | **0** | **0** |

Why each step looks this way:

1. **Payment succeeds.** We gain a claim on the provider, not cash. We also take on a debt to Ben, so that $90.00 is not ours. The commission and fee explain the remaining $6.80.
2. **Provider pays us.** One asset replaces another. We earned nothing new, so no revenue line appears.
3. **We pay Ben.** Cash leaves and the debt disappears together. Paying a debt is not an expense.

Each column's lines belong in **one database transaction**. A commit then saves all of them or none, so your records never show Ben's debt without the claim that funds it.

#### Faded example: you finish it

> [!question] A second order  
> Ben sells a shade for $50.00. Commission is 10\%, and the provider's fee is $1.75.  
> At the moment payment succeeds:
>
> - Provider owes us: $50.00 − $1.75 = **$48.25** (given)
> - We owe Ben: ______
> - Marketplace's own: ______
> - Signed entries in cents: `+4825`, `+175`, ______, ______

> [!check]- Answer & Why
>
> - We owe Ben **$45.00**, the price minus the $5.00 commission. The provider's fee does not reduce it, because the marketplace bears the fee.
> - Our own is **$3.25**, which is $5.00 − $1.75.
> - The missing entries are **−4500** (owed to Ben) and **−500** (commission).
> - Check: 4825 + 175 − 4500 − 500 = 0.

#### Abstract: the rules

For each currency separately:

$$
\text{we hold} + \text{owed to us} = \text{we owe} + \text{our own}
$$

This is your balance equation. A marketplace also needs rules the equation cannot express:

- Each successful payment is recorded **exactly once**.
- A seller is never paid **more than they are owed**.
- Money the provider or bank reports as moved **matches what we recorded**, with every difference explained.

Each is a **value-integrity invariant**. It says what must be true of the value, and it does not mention which function ran.

### First-Principles Mechanism & Misconceptions

#### Why records and money can disagree

Think of a shopkeeper's **notebook** on the counter and the **cash** in a vault in another building. Writing "paid Ben" in the notebook moves no cash. Moving cash writes nothing in the notebook.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![A shopkeeper's notebook on a counter marks a payment as paid, while the cash sits unmoved in a vault in a separate building across a street.](Attachments/ch01_it01_v1.jpg)
*The notebook records that Ben was paid, but only the vault's keeper can move the cash.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

In the picture, the **notebook** is your database, the **vault** is the bank, and the **gap** means that neither updates the other by itself. The analogy breaks in two places. A bank keeps mostly records of its own, not a drawer of your bills, but *its* records decide what can actually be spent. You also cannot walk into the vault and count; you learn what happened from the bank's reports, often later.

| Your records say | The money did | Consequence |
| --- | --- | --- |
| Ben was paid | Nothing: the bank rejected the transfer | Ben is still waiting, and your system thinks you are done |
| Nothing | A coworker paid Ben by hand on the bank's website | Your system still shows a debt and may pay Ben again |

**Boundary condition.** Rules inside your records, such as the balance equation, should hold after every commit. Rules comparing your records with the bank can differ for a while because money is in transit. Such a difference is acceptable only if you can name what causes it.

#### Misconception 1: "Our database is where the money is"

> [!question] Predict  
> Your code starts a transaction, marks Ben as paid, asks the bank to send $90.00, and the bank sends it. Your code then rolls back. What happens to the $90.00?

> [!check]- Answer & Why  
> **Refute:** Ben keeps it. Rollback undoes your uncommitted rows. It has no power over the bank.
>
> **Repair:** The database holds *statements about* money. An outside transfer is a separate event that your transaction does not contain. A technique called *two-phase commit* can make several systems commit together, but only if all of them take part in it. Do not expect an outside payment provider or bank to join your database's commit.

#### Misconception 2: "If every function passes its test, the money is safe"

```python
def record_sale(owed_to_ben):
    return owed_to_ben + 9_000      # US cents

assert record_sale(0) == 9_000      # the test passes

owed = record_sale(0)               # Ana's order
owed = record_sale(owed)            # the SAME order again
print(owed)                         # 18000
```

> [!question] Predict  
> The test passed. Which invariant is broken after the last line? Would the balance equation catch it, if every run also recorded the claim, fee and commission?

> [!check]- Answer & Why  
> **Refute:** "Recorded exactly once" is broken, and Ben could be paid $180.00 although Ana paid once. The balance equation does **not** catch it. Recording the whole sale twice doubles both sides equally.
>
> **Repair:** A test of one call checks what that call does. An invariant covers the whole history: repeats, different orderings and simultaneous sessions. "The books balance" is necessary, but it does not prove that the books are true.

Value can also be **lost**. Suppose two different $100.00 orders for Ben arrive together, under READ COMMITTED. Each session reads the total, adds 9,000 in program code, and writes the result.

| Step | Session A | Session B | Stored amount owed |
| --- | --- | --- | --- |
| 1 | Reads 0 |  | 0 |
| 2 |  | Reads 0 | 0 |
| 3 | Writes 9,000 and commits |  | 9,000 |
| 4 |  | Writes 9,000 and commits | **9,000** |

This is the lost update you have met. Each session's arithmetic is right, yet Ben is short $90.00.

#### Two more shortcuts to reject

- **"A `balance` column is enough."** One overwritten number cannot show which orders produced it. In the example above, 9,000 looks perfectly ordinary.
- **"Floating-point is fine if we round at the end."** Do not use floating-point types for money. Binary fractions cannot hold many decimal amounts exactly (`0.1 + 0.2` gives `0.30000000000000004`). Use integer minor units or an exact decimal type.

### Contrasting Cases

|  | A: cash on delivery | B: store credit | Non-example: shopping cart |
| --- | --- | --- | --- |
| Story | A diner pays a courier $20.00 in cash. The restaurant is due $16.00 and the courier $3.00. | Cara buys $50.00 of credit to spend later at the marketplace | Cara's cart shows a total of $50.00, and she has not ordered |
| Where is the real money? | In the courier's pocket | In the marketplace's account, once it arrives | Still Cara's |
| Who owes whom? | Courier owes us $20.00. We owe the restaurant $16.00 and the courier $3.00. | We owe Cara $50.00 of goods | No one |
| A rule that must hold | Cash still with the courier + cash handed in = cash collected | Credit spent + credit left = credit bought | No money rule is needed yet |

Case B contains an **entitlement**, which is a right to receive something later. The money has arrived, but it has not yet all become the marketplace's own. The cart is a non-example because a number with a dollar sign is not a debt.

| Statement | Value-integrity invariant? | Why |
| --- | --- | --- |
| "`record_sale` adds 9,000" | No | It describes one piece of code |
| "Each order is credited to its seller once" | Yes | It must hold however many times any code runs |

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can your records say "Ben was paid" while Ben has received nothing?

> [!check]- Answer & Why  
> Writing a record and moving money are separate acts performed by separate systems. A committed row proves only that your database stored the statement. Evidence of the movement has to come from the bank or provider.

> [!question] 2. Discrimination  
> Which of these are value-integrity invariants?
>
> - (a) "`pay_seller` returns `True`."
> - (b) "Total paid to a seller never exceeds the total they are owed from sales."
> - (c) "The orders page loads within 2 seconds."
> - (d) "Cara's credit spent never exceeds her credit bought."

> [!check]- Answer & Why  
> **(b) and (d).** Both limit what may be true of value across the whole history. (a) reports what one call returned, which can be `True` twice for the same debt. (c) is a speed requirement and says nothing about who holds or is owed value.

> [!question] 3. Novel transfer  
> Mira buys a $60.00 ticket for seat A12 at Theo's concert. The provider will keep $2.00 and send the rest later. The marketplace's commission is $6.00 and it bears the fee. Theo is paid after the show.
>
> Right after Mira's payment succeeds, say who owes whom. Then state one money rule and one entitlement rule that must stay true.

> [!check]- Answer & Why
>
> - The provider owes the marketplace **$58.00**.
> - The marketplace owes Theo **$54.00**.
> - The marketplace's own share is **$4.00** ($6.00 − $2.00), and $54.00 + $4.00 = $58.00.
> - Theo owes Mira admission to seat A12.
>
> **Money rule** (one example): Theo is never paid more than his share of tickets sold and not refunded.  
> **Entitlement rule:** seat A12 never has two valid ticket holders.
>
> The second rule matters even when every dollar is accounted for. Two people could each pay correctly for the same seat.

> [!question] 4. Spiral link: The Balance Equation  
> At the moment the provider sends the $96.80 to the marketplace's bank, which of assets, liabilities and equity change in total? A coworker says, "Our equation balances, so no sale was recorded twice." Are they right?

> [!check]- Answer & Why  
> **None of the totals change.** One asset (the claim on the provider) is exchanged for another (cash in the bank).
>
> The coworker is **wrong**. A sale recorded twice, with all its lines, adds equal amounts to both sides. The equation detects lopsided records, not repeated or missing whole events.

### Retention Anchors

**Primitives**

- **Multi-party value flow:** at each moment, ask who holds the money and who owes whom.
- **Records versus real money:** your database makes claims; banks and providers move money.
- **Value-integrity invariant:** what must stay true of value, whatever code runs.

**Causal edges**

- Payment succeeds → the provider owes you, and you owe the seller → cash has not necessarily arrived.
- Record and money change in separate systems → they can disagree.
- A repeated record → value duplicated. An overwritten update → value lost.

**Refuted**

- ✗ "The database is where the money is." Rollback is not a refund.
- ✗ "Passing function tests make money safe." Invariants span the whole history.
- ✗ "Balanced books are correct books." A doubled sale still balances.
