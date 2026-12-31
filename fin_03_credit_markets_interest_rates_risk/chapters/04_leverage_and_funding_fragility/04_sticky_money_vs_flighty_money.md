## Sticky Money vs Flighty Money

### Advance Organizer

On 8 March 2023, Silicon Valley Bank (SVB) said it had sold $21 billion of securities at a loss of nearly $2 billion and wanted to raise new money from investors. The next day customers pulled over $40 billion, and the bank expected more than $100 billion more to go the day after. It was closed on 10 March. [banking.senate.gov](https://banking.senate.gov/imo/media/doc/letter_to_powell_on_svb_anniversary.pdf)[federalreserve](https://www.federalreserve.gov/publications/2023-April-SVB-Evolution-of-Silicon-Valley-Bank.htm)

Much of the bank's money was in bonds that had lost market value when interest rates rose. That loss built up over about a year. The collapse took about two days. The difference in speed comes from **who had lent the bank its money**.

A few plain terms:

- A **deposit** is money a customer lends to a bank. It is the bank's liability.
- A **demand deposit** can be taken out on any day.
- A **term deposit** is locked until an agreed date, sometimes breakable for a penalty.

**Where this fits.** In *Duration Gap* (ch04.it02), you measured how a rate shock reaches equity, using a duration for liabilities. In *Hidden Losses* (ch04.it03), you saw that book value can hide a market-value loss. This unit asks where the liability duration comes from. For many deposits no contract states it, so someone has to **assume** it.

---

### Entry Prediction

> [!question] Commit before reading on  
> A bank has 1,000 customers:
>
> - 990 households hold $20,000 each.
> - 10 companies hold $8,000,000 each.
>
> Deposit insurance covers each customer up to $250,000. So 99% of customers are fully protected.
>
> What share of the bank's **money** is unprotected: about 1%, 20%, 50% or 75%?

> [!check]- Answer & Why  
> About **78%**.
>
> - Household money: $990 \times 20{,}000 = \$19.8$ million, all covered.
> - Company money: $10 \times 8{,}000{,}000 = \$80$ million.
> - Uncovered company money: $10 \times (8{,}000{,}000 - 250{,}000) = \$77.5$ million.
> - Share: $77.5 / 99.8 \approx 77.7\%$.
>
> Counting customers says "very safe". Counting money says most of the funding has a reason to worry. A bank has to repay money, not headcount.

---

### Intuition to Formalism

#### Step 1: Who is protected?

**Deposit insurance** is a promise, usually backed by a government agency, to repay depositors if their bank fails. The **deposit insurance limit** is the most that promise covers. In the United States it is $250,000 per depositor, per insured bank, for each ownership category (an ownership category is the legal form of holding, such as a single or a joint account). Limits differ by country. [pymnts](https://www.pymnts.com/legal/bank-regulation/2026/fdic-deposit-rule-gives-banks-more-room-for-business-cash/)

A depositor with $1,000,000 in one account therefore has $250,000 insured and $750,000 **uninsured**. The insured part has little reason to flee. The uninsured part can be lost, and whoever leaves first gets paid in full.

#### Step 2: Do they leave together?

**Uninsured depositor concentration** asks two questions:

1. What share of deposits is above the limit?
2. Is that money held by a few depositors, or by a group that shares news and tends to act together?

SVB scored badly on both. About 94% of its deposits were uninsured at the end of 2022, and they were heavily concentrated in technology and life sciences companies backed by venture capital (investors who fund young firms). [federalreserve](https://www.federalreserve.gov/publications/2023-april-svb-evolution-of-silicon-valley-bank.htm)[banking.senate.gov](https://banking.senate.gov/imo/media/doc/letter_to_powell_on_svb_anniversary.pdf)

#### Step 3: Sort by why and how fast

| Type of money | Why it would leave | How fast |
| --- | --- | --- |
| Locked term deposit | The date arrives | Set by contract |
| Insured everyday household accounts | Needs the cash, or slowly finds a better rate | Slow |
| Insured money attracted by a top rate | A better rate appears | Medium to fast |
| Uninsured, many unrelated holders | Bad news or a better rate | Fast |
| Uninsured, few or connected holders | Fear of being last | Hours |

```mermaid
flowchart TD
    A["A block of deposits"] --> B{"Can it leave today?"}
    B -->|No| T["LOCKED: contract sets the clock"]
    B -->|Yes| C{"Above the insurance limit?"}
    C -->|No| D{"There mainly for a high rate?"}
    D -->|No| S["STICKY: tends to stay for years"]
    D -->|Yes| P["PRICE-DRIVEN: leaves for better offers"]
    C -->|Yes| E{"Few or connected holders?"}
    E -->|No| M["WATCHFUL: may leave on bad news"]
    E -->|Yes| F["FLIGHTY: can all leave at once"]
```

This is a first-pass sort. Real depositors can differ from their category.

#### Step 4: Put a clock on it

The **contractual maturity** of a demand deposit is today. Yet many such balances sit still for years. **Behavioral maturity** is how long the bank *expects* money to actually stay, judged from how depositors behave.

It is an estimate, not a fact. It goes straight into the liability duration.

#### Step 5: The general rule

Sort deposits into blocks. Give each block a duration based on its behavioral maturity. Take the value-weighted average:

$$
D_L = \sum_i w_i D_i
$$

Here $w_i$ is block $i$'s share of liabilities and $D_i$ its modified duration. Then, as before:

$$
\text{Gap} = D_A - \frac{L}{A}D_L \qquad \Delta E \approx -\,\text{Gap} \times A \times \Delta y
$$

($D_A$ is asset duration, $A$ assets, $L$ liabilities, $\Delta E$ the change in economic value of equity, $\Delta y$ the rate change.)

If one block is assumed to stay longer than it really will:

$$
\text{Gap understated by} = \frac{\text{that block}}{A} \times (D_{\text{assumed}} - D_{\text{true}})
$$

---

### Worked Example: Harbor Bank

All figures are in millions, and the block durations are illustrative assumptions.

| Assets |  | Liabilities and equity |  | Bank's assumed $D$ |
| --- | --- | --- | --- | --- |
| Cash ($D=0$) | 10 | Insured household deposits | 45 | 4 |
| Bonds ($D=5$) | 90 | Term deposits | 15 | 2 |
|  |  | Uninsured, connected firms | 30 | 3 |
|  |  | Equity | 10 |  |

**1. Asset duration.** $D_A = 0.1(0) + 0.9(5) = 4.5$. Cash does not change value when rates move, so only the bonds contribute.

**2. The bank's liability duration.** $(45 \times 4 + 15 \times 2 + 30 \times 3)/90 = 3.33$.

**3. The bank's gap.** $4.5 - 0.9 \times 3.33 = 1.5$.

**4. Sort the money honestly.** The 30 is uninsured and connected. On the day it matters it can leave at once, so its duration is about 0, not 3.

**5. Corrected gap.** $D_L = (180 + 30 + 0)/90 = 2.33$, so the gap is $4.5 - 0.9 \times 2.33 = 2.4$.

**6. Apply a 2-point rate rise.**

|  | Gap | Equity lost | Equity left |
| --- | --- | --- | --- |
| Bank's model | 1.5 | 3.0 | 7.0 |
| Honest sort | 2.4 | 4.8 | 5.2 |

No bond changed. One assumption hid 1.8 million of loss. The shortcut agrees: $\frac{30}{100} \times (3 - 0) = 0.9$ years of missing gap.

### Faded Example: Reef Bank

Assets are 200: cash 20, and bonds 180 with $D=6$. Deposits are 184: insured households 92 (assumed $D=4$) and uninsured connected firms 92 (assumed $D=3$). Equity is 16.

> [!question] Your turn
>
> 1. Find the bank's gap.
> 2. Find the gap if the uninsured block has $D=0$.
> 3. Rates rise 3 points. What equity does each version predict?

> [!check]- Answer & Why
>
> 1. $D_A = 0.9 \times 6 = 5.4$. $D_L = (4+3)/2 = 3.5$ because the blocks are equal. Gap $= 5.4 - 0.92 \times 3.5 = 2.18$.
> 2. $D_L = (4+0)/2 = 2$. Gap $= 5.4 - 0.92 \times 2 = 3.56$.
> 3. Model: $16 - 2.18 \times 200 \times 0.03 = 16 - 13.08 = +2.92$. Honest: $16 - 3.56 \times 200 \times 0.03 = 16 - 21.36 = -5.36$.
>
> **Why it matters:** the model says "badly hurt but solvent". The honest sort says **insolvent**. The sign of equity depends on the deposit assumption. (A 3-point move is large, so these first-order figures are approximate.)

---

### First-Principles Mechanism & Misconceptions

#### Why sticky money protects a bank

Suppose a bank pays little interest on money that really will stay for three years. When market rates rise, the present value of what it owes **falls**, just as a bond's price falls. That fall in the liability offsets part of the fall in the assets.

If the money leaves today, the bank must repay the full face amount. The offset disappears.

So stickiness needs two things: the money **stays**, and its rate **stays low**. Money that remains only because the bank keeps raising its rate gives much less protection.

#### Why concentration is dangerous

Take 100 equal deposits and two patterns of behavior:

| Pattern | A typical week | Long-run average leaving |
| --- | --- | --- |
| Each decides separately, 5% chance per week | About 5 leave | 5 per week |
| All move together, in 5 weeks out of 100 | Nobody leaves | 5 per week |

The averages match. Cash for 10 withdrawals would cover the first bank in nearly every week. It would fail the second bank every time the group moved.

#### Misconception 1: "Deposits are stable because most customers rarely withdraw"

> [!question] Predict  
> A bank's records show ten quiet years. Is that good evidence the money will stay next month?

> [!check]- Answer & Why  
> **Refute:** quiet years show behavior when depositors had no reason to move. In your entry puzzle, 990 calm households held only about 20% of the money.
>
> **Repair:** count money, not customers. Ask what each block would do on the bad day, not the typical day.

#### Misconception 2: "All deposits are equally likely to leave"

One $8,000,000 company balance and four hundred $20,000 household balances add to the same total. The company has $7,750,000 at risk and one person can move it. The households have nothing above the limit and would need four hundred separate decisions. **Repair:** sort first, then average.

#### Misconception 3: "Cash trouble and insolvency are separate problems"

*Illiquid* means unable to pay cash when asked. *Insolvent* means assets are worth less than liabilities. Take a bank with cash 10, bonds 90 ($D=5$), deposits 90 and equity 10. Rates rise 3 points.

> [!question] Predict  
> The bonds will repay in full at maturity. Can we say whether this bank is solvent without knowing about its depositors?

> [!check]- Answer & Why  
> **No.**
>
|  | Deposits stay ($D_L=3$) | Deposits leave now ($D_L=0$) |
| --- | --- | --- |
| Book equity before any sale | 10 | 10 |
| Fall in bond value | 13.5 | 13.5 |
| Offsetting fall in liability value | 8.1 | 0 |
| Economic value of equity | **+4.6** | **−3.5** |
>
> Check the right column directly: cash 10 plus bonds worth 76.5 gives 86.5, which cannot repay 90.
>
> **Repair:** during a panic, the funding decides what the assets must be worth *today*. Forced sales turn unrealized losses into recorded ones, and visible losses can frighten more depositors.

#### Misconception 4: "A hedge removes the risk"

A hedge is sized from a measured gap. Suppose Harbor Bank hedges away its modelled gap of 1.5 years. The honest gap was 2.4, so **0.9 years stay unprotected**. A hedge on bond values also does nothing to make a depositor stay.

SVB shows both errors in one place. According to the Federal Reserve's review, in 2022 the firm changed its deposit duration assumptions to deal with a breach of its risk limit instead of managing the real risk, and also removed rate hedges. [federalreserve](https://www.federalreserve.gov/publications/files/svb-review-20230428.pdf)

#### Boundary conditions

- Insurance weakens the motive to flee from fear. It does not stop depositors leaving for a better rate.
- Uninsured money is not always instant. Firms that rely on a bank for payroll and payments may be slower to move.
- Behavioral maturity can **shorten when rates rise**, because savers start looking for better offers. The offset can shrink just when it is needed.
- Governments sometimes protect uninsured depositors in an emergency, as the US did for SVB. A depositor cannot count on that in advance.
- **Contagion:** depositors at similar banks may ask whether theirs is next. Signature Bank, where almost 90% of deposits were uninsured, failed two days after SVB. [fdic](https://www.fdic.gov/system/files/2024-07/options-deposit-insurance-reform-section-2.pdf)

---

### Contrasting Cases

|  | Start-up bank | Town bank | Online high-rate bank | **Non-example:** 5-year bond the bank issued |
| --- | --- | --- | --- | --- |
| Funding | Large connected firms | Many households | Insured rate-seekers | Investors who cannot demand early repayment |
| Above limit? | Mostly | Mostly not | No | Insurance does not apply |
| Main exit reason | Fear | Cash needs | Price | Maturity date |
| Exit pattern | Sudden | Slow | As rivals outbid | Fixed |
| Behavioral maturity | Near 0 in a panic | Often long | Short unless the bank pays up | No estimate needed: contract sets it |

The bond is a non-example because there is no depositor behavior to guess. Its duration still follows from its cash-flow schedule.

---

### Exit Check

> [!question] 1. Mechanism recall  
> Why can running be sensible for an uninsured depositor, even one who thinks the bank is probably fine?

> [!check]- Answer & Why  
> Leaving early costs little: the hassle of moving. Staying and being wrong can cost the uninsured balance. Early leavers are paid in full while cash lasts. If others run, forced sales can make a weak bank fail, so each person's fear of others running is itself a reason to run.

> [!question] 2. Discrimination  
> Rank these from stickiest to flightiest:
>
> - (a) salary accounts of 40,000 households, all well under the limit
> - (b) 12 linked tech firms with $30 million each in demand accounts
> - (c) 5-year term deposits that cannot be broken
> - (d) insured savers who arrived last month for the top advertised rate

> [!check]- Answer & Why  
> **c, a, d, b.**
>
> - (c) cannot leave before the date.
> - (a) can leave but has little reason to.
> - (d) is insured, yet came for price and may go for price.
> - (b) is mostly uninsured, concentrated and connected.
>
> Note that (d) shows "insured" is not the same as "sticky".

> [!question] 3. Novel transfer  
> Cedar Bank has assets of 500 and equity of 20. Its model shows a gap of 1.0 year, and it has hedged that to zero. The model assumes 150 of deposits stay with $D=4$. These belong to a few connected property developers, far above the limit. Rates rise 2.5 points and the developers can leave at once. What loss was the bank missing, and what can the hedge not do?

> [!check]- Answer & Why  
> Missing gap: $\frac{150}{500} \times (4 - 0) = 1.2$ years.
>
> Loss: $1.2 \times 500 \times 0.025 = 15$. That takes equity from the modelled 20 down to about **5**.
>
> The hedge was sized to the wrong gap, and it cannot keep the developers from leaving. The bank still needs up to 150 in cash quickly, possibly by selling assets.

> [!question] 4. Spiral link (ch01.it01 and ch04.it03)  
> "The bank bought safe bonds, and the loss is only on paper." Which two hidden conditions does this sentence rely on?

> [!check]- Answer & Why
>
> 1. **"Safe" means safe from default, not from price falls.** A rate rise still lowers market value.
> 2. **"Only on paper" requires funding that stays** long enough, and cheaply enough, for the bank to hold the bonds.
>
> If depositors leave, the bank may have to sell, and the paper loss becomes a real one.

---

### Retention Anchors

**Primitives**

- **Deposit insurance limit:** the most that is protected, applied per depositor under the scheme's rules.
- **Uninsured depositor concentration:** how much money is unprotected, and whether its holders act together.
- **Behavioral maturity:** how long money is *expected* to stay. It is an assumption.

**Causal edges**

- Above the limit → reason to leave first.
- Few or connected holders → withdrawals arrive together.
- Overstated stay → overstated $D_L$ → understated gap → undersized hedge.
- Funding leaves → forced sales → hidden losses become real.

**Refuted**

- "Customers rarely withdraw, so deposits are stable." Count money on the bad day.
- "All deposits are alike." Sort by why and how fast.
- "Cash trouble is separate from solvency." In a panic, funding decides whether losses can be waited out.
- "We hedged, so we are safe." A hedge is only as good as the gap it was sized on.

**One line to keep:** sticky is a *reason to stay*, not just a *history of staying*.
