## The Bank That Bought Safe Bonds

### Advance Organizer

This chapter shows three financial wrecks before building the formal tools. This first one is about **a change in interest rates** hurting a lender whose borrowers never miss a payment. The next wreck follows a lending boom that turns.

You need three earlier ideas:

- **Present value** is what a future payment is worth today: divide it by the growth that money could earn while you wait.
- **A debt contract** says who owes whom: the borrower owes principal (the amount borrowed), usually with coupons (regular interest payments), by set dates, the last of which is maturity.
- **A balance sheet** always satisfies assets = liabilities + equity, where equity is what is left for the owners and is the cushion that absorbs losses.

Two words for this story: a **bond** is a debt contract that its owner can sell to someone else before maturity, and a **deposit** is money a customer leaves at a bank, which the bank owes back, often on demand. A deposit is therefore the bank's liability.

> [!question] Entry Prediction  
> A bank puts most of its depositors' money into government bonds. Assume the government will certainly pay every coupon and all the principal. Can these bonds help destroy the bank? Choose **yes** or **no**, and write one sentence saying how or why not.

> [!check]- Answer & Why  
> **Yes.** "The borrower will pay" answers what you receive if you *wait*. It does not answer what someone will pay you *today*. If the bank has to sell before maturity, and buyers now offer less than the bank paid, the bank takes a real loss. The rest of this unit traces how that loss can become fatal.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One bond, one surprise

You pay $100 for a bond. In one year it pays back $100 of principal plus a $2 coupon.

Right after you buy it, interest rates jump. New one-year bonds now pay 5%. A large, fast, unexpected move like this is an **interest-rate shock**. Here the rate rose by 3 percentage points, or 300 basis points.

You want to sell your old bond. What will a buyer pay? The buyer can earn 5% elsewhere, so your $102 is worth its present value at 5%:

$$
\frac{102}{1.05} = 97.14
$$

No one gains by paying you $100. Your bond now has two different values:

| Name | Question it answers | Our bond |
| --- | --- | --- |
| **Repayment value** | What principal does the borrower hand back at maturity? | $100 |
| **Market value** | What will a buyer pay for the bond today? | $97.14 |

The borrower's promise has not changed. What has changed is what else a buyer could do with the money.

#### Step 2: Put the bonds inside a bank

Cedar Bank is invented. It has $10 million of cash and $90 million (principal) of 2% government bonds with eight years left. It owes depositors $90 million, so its equity is $10 million.

After the shock, buyers offer only **$80 per $100** of principal for these bonds. That is a much bigger mark-down than in the one-year example. Take $80 as a quoted market price; calculating it for a many-year bond comes later.

<!-- tapestry-visual:start id=ch01.it01.v1 -->
![Cutaway bank with old 2% bonds tagged at 80 dollars beside a new 5% bond tagged at 100 dollars, depositors queuing at the door, and a thin cracked floor labeled equity under the building.](Attachments/ch01_it01_v1.jpg)
*One bank, three pressures: cheaper old bonds, people wanting cash, and a thin cushion underneath.*
<!-- tapestry-visual:end id=ch01.it01.v1 -->

In the picture, compare the **old 2% bonds** with the **new 5% bond**, then look at the **depositor queue** and the **thin equity floor**. The floor is only an analogy. Equity is not a pile of money or a physical object. It is the subtraction *assets minus liabilities*, so it shrinks whenever assets lose value and debts do not.

#### Step 3: Two views of the same bank

Banks may be allowed to keep bonds they intend to hold until maturity recorded at about what they paid. The **books** then look unchanged even though the market price has fallen.

| $ millions | On the books | At market value |
| --- | --- | --- |
| Cash | 10 | 10 |
| Bonds | 90 | $90 \times 0.80 = 72$ |
| **Total assets** | **100** | **82** |
| Deposits owed | 90 | 90 |
| **Equity** | **10** | **−8** |

The $18 million gap is a **paper loss**: a fall in market value on something not yet sold. Deposits do not fall with it. Cedar still owes $90 million.

#### Step 4: Worked example, round by round

**Round 1: ordinary withdrawals.** Customers need $20 million to pay their own bills.

1. Cedar pays the first $10 million from cash, because cash can be handed over without selling anything.
2. It still needs $10 million, and it cannot wait eight years. It must sell bonds. A sale made because cash is needed *now*, even at a poor price, is a **forced sale**.
3. To find the principal to sell, $S$, solve $0.80S = 10$, giving $S = 12.5$.
4. Cedar gives up bonds recorded at $12.5 million and receives $10 million. The $2.5 million difference is now a loss on the books, so equity falls to $7.5 million.

**Round 2: the news gets out.** Depositors hear that Cedar sold at a loss. They wonder how many more losses are sitting in the vault, and they all ask for their money. When many depositors rush to withdraw because they fear the bank cannot pay everyone, that is a **bank run**.

1. Cedar owes $70 million and has no cash left.
2. It sells all $77.5 million of remaining bonds and receives $77.5 \times 0.80 = 62$.
3. The loss on this sale is $15.5 million, more than the $7.5 million cushion.
4. Cedar is $8 million short. It fails.

| $ millions | Start | After round 1 | After round 2 |
| --- | --- | --- | --- |
| Cash | 10 | 0 | 62 |
| Bonds (principal) | 90 | 77.5 | 0 |
| Deposits owed | 90 | 70 | 70 |
| Equity | 10 | 7.5 | **−8** |

Notice the last number. The total loss is $2.5 + 15.5 = 18$, exactly the paper loss that existed before anyone withdrew. In this model the sales did not *invent* the loss. They turned it into a loss Cedar could no longer wait out.

#### Step 5: The chain

```mermaid
flowchart TD
    A["Interest-rate shock"] --> B["Old bonds: market value falls below repayment value"]
    B --> C{"Withdrawals bigger than cash?"}
    C -- "No" --> D["Paper loss only, for now"]
    C -- "Yes" --> E["Forced sale"]
    E --> F["Loss hits the books and equity shrinks"]
    F --> G["News of the loss"]
    G --> H["Bank run"]
    H --> I{"Can cash and bond sales pay everyone?"}
    I -- "No" --> J["Bank fails"]
    I -- "Yes" --> K["Depositors paid, cushion smaller"]
```

#### Step 6: The general rule

Let $C$ be cash, $F$ the principal of the bonds, $q$ the market price per $1 of principal, $D$ deposits, and $W$ the amount withdrawn.

$$
\text{book equity} = C + F - D \qquad \text{market equity} = C + qF - D
$$

If $W \le C$, no sale is needed. If $W > C$, the bank must sell principal $S$, and takes a loss:

$$
S = \frac{W - C}{q} \qquad \text{loss} = (1-q)S
$$

The most the bank can raise is $C + qF$. So **if every depositor runs** and $D > C + qF$, someone cannot be paid. That is the same statement as *market equity is below zero*.

This rule assumes bonds were bought at their principal amount, the price stays at $q$ however much is sold, and no one else lends to or rescues the bank.

> [!question] Faded Example: Birch Bank  
> Birch has cash 15, bonds 105 (principal) and deposits 108, all in $ millions. The market price is $q = 0.90$. Depositors withdraw 33, and later everyone else runs.
>
> 1. Book equity is 12. Market equity is ____.
> 2. In the first withdrawal, Birch must sell principal of ____, losing ____.
> 3. In the run, the remaining bonds raise ____ against deposits of ____. Does Birch pay everyone?

> [!check]- Answer & Why
>
> 1. $15 + 0.90 \times 105 - 108 = 1.5$. It is positive, but barely.
> 2. Cash covers 15, so 18 must come from bonds: $S = 18/0.90 = 20$, and the loss is 2.
> 3. The remaining 85 of bonds raises $0.90 \times 85 = 76.5$ against deposits of $108 - 33 = 75$. **Everyone is paid**, with 1.5 left over.
>
> Birch and Cedar both face a shock, a forced sale and a run. The difference is that Birch's cushion is bigger than its *whole* paper loss. It survives only if the price holds at 0.90.

### First-Principles Mechanism & Misconceptions

#### Why the run feeds itself

Suppose you have $100 at a bank. You think there is a 1 in 10 chance that others will run, and that if you stay during a run you will recover only $60. Assume you can withdraw in time at no cost.

| Your choice | Expected amount you get |
| --- | --- |
| Withdraw now | $100 |
| Stay | $0.9 \times 100 + 0.1 \times 60 = 96$ |

Withdrawing wins even though you think a run is unlikely. Every other depositor can reason the same way, so fear of a run can produce one.

This weakens when deposits are **insured**, meaning a public agency guarantees repayment up to a limit. A fully insured depositor who trusts the guarantee gets $100 either way and has much less reason to rush.

#### Misconception 1: "A bond that will not default cannot cause a loss."

**Predict.** A bond carries the top safety grade, often written AAA, meaning a rating firm judges the borrower very unlikely to default (fail to pay as promised). Is its holder safe from a large loss?

**Refute.** No. Cedar's borrower never defaulted, yet Cedar lost $18 million of market value. The grade addresses whether the borrower will pay. It does not promise what a buyer will pay before maturity. It also does not rule out a rare but severe bad outcome, often called **tail risk**, arriving by another route, such as a rate shock followed by a run.

**Repair.** Ask two separate questions: *Will it repay?* and *What would it sell for if I needed cash today?*

#### Misconception 2: "Paper losses are harmless, because the bonds repay in full eventually."

**Predict.** If Cedar never sells, has it lost nothing?

**Refute.** Waiting has a cost. Each $100 of old bonds pays $2 a year, while $100 in new bonds would pay $5. Over eight years that is $3 \times 8 = 24$ dollars of coupons given up. And "eventually" helps only if the bank can last that long, which depends partly on depositors choosing to stay.

**Repair.** A paper loss is a real fall in what the asset is worth today. Patience can recover the principal, but patience has a price and may not be available.

#### Misconception 3: "Cedar only had a cash problem. Underneath, it was fine."

**Predict.** Would more time to find cash, with nothing else changed, have meant Cedar was sound?

**Refute.** Its market equity was already −8. Its assets were worth less than its debts before the first withdrawal. Time could help only through things outside this example, such as a fall in rates, new money from owners or a rescue.

**Repair.** Running out of cash and having too little value are different measurements, but a run connects them: raising cash by selling cheaper assets eats the cushion, and a shrinking cushion makes more people want cash. Even Birch, with positive market equity, would fail if hurried selling pushed the price below $75/85 \approx 0.882$.

### Contrasting Cases

Each variation changes something important about Cedar. Amounts are in $ millions.

| Case | What differs | Forced sale? | Outcome |
| --- | --- | --- | --- |
| Cedar | Shock, thin cushion, withdrawals and run | Yes | Fails, 8 short |
| Patient Bank | Only 6 is withdrawn | No, cash covers it | Still open. Books show equity 10, market value shows −8 |
| Thick-Cushion Bank | Deposits 70, equity 30, everyone runs | Yes | Raises 82, pays 70, keeps 12 |
| **Non-example:** no shock | Price stays 1.00, everyone runs | Yes | Raises 100, pays 90, keeps 10. No rate-shock loss |

A bank that loses money because a borrower stops paying is also a **non-example**: that loss comes from default, not from a rate shock.

#### The real case behind the model

Silicon Valley Bank (SVB), a US bank, failed in March 2023. These points follow the public record, including the Federal Reserve's April 2023 review:

- SVB had put much of a rapid inflow of deposits into government and government-agency-backed bonds paying fixed, low rates. US interest rates then rose by more than 4 percentage points in about a year.
- On 8 March it announced that it had sold about $21 billion of securities at an after-tax loss of about $1.8 billion, and that it sought new money from investors.
- On 9 March depositors tried to withdraw about $42 billion. Regulators closed the bank on 10 March.
- More than nine-tenths of its deposits were above the insurance limit at the end of 2022. On 12 March US authorities announced that all depositors would nevertheless be protected.

Cedar is a simplification. SVB also had loans, different accounting groups of bonds, customers concentrated in one industry and serious management weaknesses.

### Exit Check (Unassisted Production)

Write your answers before opening any of them.

> [!question] 1. Mechanism recall  
> Without looking back, explain how a bank can fail when none of its bonds misses a payment.

> [!check]- Answer & Why  
> Rates jump → old low-coupon bonds sell for less than their repayment value → withdrawals exceed cash → the bank makes a forced sale and books a loss → news triggers a run → more bonds must be sold → the money raised cannot cover deposits. The key link is that deposits are still owed in full while the assets now sell for less.

> [!question] 2. Discrimination  
> Which is a forced sale, and which is a bank run?  
> (a) A bank chooses to sell some bonds to buy others, with plenty of cash on hand.  
> (b) A bank sells bonds because today's withdrawals exceed its cash.  
> (c) Many customers withdraw on payday to pay rent.  
> (d) Customers rush to withdraw because they fear others will empty the bank first.

> [!check]- Answer & Why  
> **(b)** is the forced sale: the bank cannot postpone it. **(d)** is the run: fear about other withdrawals drives it. In (a) the bank could have waited, even if it sells at a loss. In (c) the withdrawals are large but come from ordinary needs, not from fear about the bank.

> [!question] 3. Transfer: new numbers  
> Harbor Bank has cash 8, bonds 120 (principal) and deposits 112. The market price is 0.85. Depositors withdraw 25, then everyone else runs. Find book equity and market equity at the start, the loss in the first sale, and the final shortfall. After the first withdrawal, what minimum price would let Harbor pay everyone?

> [!check]- Answer & Why
>
> - Book equity is $8 + 120 - 112 = 16$. Market equity is $8 + 102 - 112 = -2$.
> - The first sale needs 17 in cash: $S = 17/0.85 = 20$, a loss of 3.
> - Then 100 of bonds faces 87 of deposits. The bonds raise 85, so Harbor is **2 short**.
> - It needs $100q \ge 87$, so $q \ge 0.87$.
>
> A healthy-looking book equity of 16 did not protect Harbor, because the paper loss was 18.

> [!question] 4. Transfer: a new setting  
> A scholarship fund holds government bonds that mature in ten years. It owes nothing until then, and no one can demand money early. Rates jump. Does it have a paper loss? Should you expect a forced sale or a run?

> [!check]- Answer & Why  
> It **does** have a paper loss, since buyers will pay less for its old bonds today, and it earns less than newer bonds pay. You should **not** expect a forced sale or a run from this setup, because nobody can require cash before the bonds repay. The same bonds are far more dangerous when funded by money that can leave at any moment.

> [!question] 5. Spiral link: present value and the equity cushion  
> A bank's only asset is $1,000 (principal) of bonds that each year pay a 3\% coupon and have one year left. It owes $960. The rate on new one-year bonds jumps to 8%. What is its equity on the books and at market value?

> [!check]- Answer & Why  
> Book equity is $1000 - 960 = 40$. The bonds pay 1,030 in one year, so their market value is $1030/1.08 = 953.70$. Market equity is $953.70 - 960 = -6.30$. Present value sets the new asset value, and the balance sheet passes the whole fall to equity because the debt is unchanged.

### Retention Anchors

**Primitives**

- **Interest-rate shock:** a large, fast, unexpected change in rates.
- **Repayment value and market value:** what the borrower repays at maturity, and what a buyer pays today.
- **Forced sale:** selling because cash is needed now.
- **Bank run:** a rush to withdraw driven by fear that the bank cannot pay everyone.

**Causal edges**

- Rates jump → old low-coupon bonds lose market value.
- Withdrawals exceed cash → forced sale → paper loss hits the books.
- News of the loss → run → more forced sales.
- Paper loss bigger than the cushion, plus a full run → the bank cannot pay from its own assets.

**Refuted**

- "No default means no loss." The price can fall while the promise holds.
- "Paper losses are harmless." Waiting costs income and may be impossible.
- "It was only a cash problem." In a panic, shortage of cash and loss of value can feed each other.
