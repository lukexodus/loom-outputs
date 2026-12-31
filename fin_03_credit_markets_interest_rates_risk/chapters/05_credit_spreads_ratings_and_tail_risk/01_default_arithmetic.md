## Default Arithmetic

### Advance Organizer

**Goal.** Given money that someone owes, work out how much the lender loses *if* the borrower fails to pay, and how much it loses *on average*. Then use both numbers to compare borrowers.

**Refreshers**

- **Debt contracts (ch00.it05):** one party owes another a stated amount at a stated time, and **default** means failing to pay as promised.
- **Counting risk (ch00.it07):** a probability can be read as a frequency, and an average weights each outcome by how often it happens.

**When this applies.** Use it for any loan, bond, unpaid bill or deposit where the party owing you might not pay.

This is a different loss from a rate shock. Silicon Valley Bank failed in March 2023 after rising rates cut the market value of its government and government-backed securities and depositors ran. Those securities carried very little default risk. This unit measures the *other* route to loss: the money owed is not paid in full.

> [!question] Entry Prediction  
> A lender makes two loans of $500,000. Loan P has a 1% chance of default this year and Loan Q has a 4% chance. Which loan could cost the lender more money? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **You cannot tell yet.** The chance of default says *how often* loss happens, not *how much* is lost when it does. You also need to know how much the lender gets back after a default. The worked example shows a 1% loan that can lose far more than a 4% loan.

### Conceptual Why + Worked Example

#### Step 1: Count outcomes

A lender makes **1,000 loans of $10,000 each**. Over one year, 20 borrowers default. For each defaulted loan, the lender sells the collateral and collects $4,000. All borrower figures in this unit are invented for illustration.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 330" role="img" aria-label="Of 1,000 loans, 980 repay and 20 default. Each defaulted loan of 10,000 dollars splits into 4,000 recovered and 6,000 lost.">  
<title>Frequency tree of 1,000 loans (svg_diagram)</title>  
<rect width="640" height="330" fill="`#ffffff`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="320" y="22" font-weight="bold">Frequency tree of 1,000 loans (svg_diagram)</text>  
<rect x="220" y="36" width="200" height="38" fill="none" stroke="`#111111`" />  
<text x="320" y="60">1,000 loans of $10,000</text>  
<line x1="270" y1="74" x2="150" y2="125" stroke="`#111111`" />  
<line x1="370" y1="74" x2="470" y2="125" stroke="`#111111`" />  
<rect x="60" y="125" width="180" height="38" fill="none" stroke="`#111111`" />  
<text x="150" y="149">980 repay</text>  
<rect x="380" y="125" width="180" height="38" fill="none" stroke="`#111111`" />  
<text x="470" y="149">20 default (PD = 2%)</text>  
<text x="150" y="185">default loss: 0</text>  
<line x1="470" y1="163" x2="470" y2="200" stroke="`#111111`" />  
<text x="470" y="218">each defaulted $10,000 splits into</text>  
<rect x="320" y="230" width="120" height="38" fill="`#dbeafe`" stroke="`#111111`" />  
<rect x="440" y="230" width="180" height="38" fill="`#fecaca`" stroke="`#111111`" />  
<text x="380" y="254">back $4,000</text>  
<text x="530" y="254">lost $6,000</text>  
<text x="380" y="288">recovery = 40%</text>  
<text x="530" y="288">LGD = 60%</text>  
<text x="320" y="318" font-weight="bold">Total lost: 20 × $6,000 = $120,000</text>  
</g>  
</svg>

Spread the $120,000 over all 1,000 loans and the average loss is **$120 per loan**.

#### Step 2: Name the three quantities

| Term | Meaning | Here |
| --- | --- | --- |
| **Exposure at default (EAD)** | Amount owed to you at the moment of default | $10,000 |
| **Probability of default (PD)** | Fraction of similar borrowers who default within a stated period | 20 / 1,000 = 2% per year |
| **Recovery rate** | Fraction of the exposure you get back after default | 4,000 / 10,000 = 40% |
| **Loss given default (LGD)** | Fraction of the exposure you lose *if* default happens | 1 − 40% = 60% |
| **Expected loss (EL)** | Average loss per loan, counting those that repay | $120 |

A default therefore does **not** mean losing everything. Here the lender loses 60%, because 40% comes back.

#### Step 3: See why the three multiply

Total loss is (number of defaults) × (loss on each):

$$
\underbrace{(1000 \times 0.02)}_{\text{defaults}} \times \underbrace{(10{,}000 \times 0.60)}_{\text{loss on each}} = 120{,}000
$$

Divide by the 1,000 loans, and the loan count cancels:

$$
EL = EAD \times PD \times LGD = 10{,}000 \times 0.02 \times 0.60 = 120
$$

This is the weighted average from ch00.it07 with two outcomes: 98% of the time you lose 0, and 2% of the time you lose 6,000.

No single loan loses $120. Each one loses either **$0** or **$6,000**.

#### Step 4: Compare two borrowers

Borrower A owns a warehouse and pledges it as collateral. Borrower B is a software firm that pledges nothing (an **unsecured** loan). Both owe $500,000.

| Calculation | A | B | Why this step |
| --- | --- | --- | --- |
| PD, one year | 4% | 1% | How often |
| Recovery rate | 75% | 20% | A warehouse can be sold; B offers little to seize |
| LGD = 1 − recovery | 25% | 80% | Keep only the part lost |
| Loss if default = EAD × LGD | $125,000 | $400,000 | How much, on a bad outcome |
| EL = PD × loss if default | $5,000 | $4,000 | Average over good and bad outcomes |

**Reading the result.** A has the higher expected loss. B has one quarter of A's default probability, yet loses 3.2 times as much when it defaults. A lender who could not survive a $400,000 hit should worry about B despite its low PD.

### Faded Example

> [!question] Fill in the blanks  
> A delivery company owes $200,000. Its one-year PD is 3\%. If it defaults, the lender seizes its trucks, sells them for $130,000 and pays $10,000 in selling costs.
>
> 1. EAD = ______
> 2. Net amount recovered = ______
> 3. Recovery rate = ______ and LGD = ______
> 4. Out of 1,000 such loans, ______ default, for a total loss of ______
> 5. EL per loan = ______
> 6. A single defaulted loan loses ______

> [!check]- Answer & Why
>
> 1. **$200,000.** This is what is owed, not what the trucks are worth.
> 2. **$120,000** (130,000 − 10,000). Money spent collecting never reaches the lender.
> 3. **60% and 40%.** 120,000 / 200,000 = 0.60, and LGD is the rest.
> 4. **30 loans and $2,400,000** (30 × 80,000).
> 5. **$2,400** (2,400,000 / 1,000). Check: 200,000 × 0.03 × 0.40 = 2,400.
> 6. **$80,000.** That is 33 times the expected loss, because EL averages in the 970 loans that lose nothing.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| PD has no time period | "2%" per year and over five years are very different claims | State the period every time |
| One-year PD used for a three-year loan | The figure covers only the first year | If 2% of *survivors* default each year, the three-year PD is $1 - 0.98^3 \approx 5.88\%$ |
| Collateral worth more than the debt | The formula appears to give negative LGD | The lender is repaid only what it is owed, so LGD stops at 0 |
| Borrower draws more before failing | Today's balance understates EAD | On a credit line (borrowing allowed up to a limit), estimate the balance at default |
| Forced sale of collateral | Price impact lowers recovery, especially when many sell at once | Test a lower recovery rate |
| Recovery arrives late | Later money is worth less today | Discount it: $4,000 received in two years at 5\% is worth about $3,628 now, so LGD rises from 60% to about 63.7% |
| Market value falls with no default | EL does not measure this loss | Assess rate sensitivity separately |

Two further limits matter:

- **PD and LGD are estimates.** They usually come from past borrowers or models, and conditions can change.
- **EL is an average, not a ceiling.** In a given year, far more than 20 of the 1,000 borrowers could default.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Borrower M owes $40,000, has a one-year PD of 5\%, and would repay $30,000 after default. Borrower N owes $150,000, has a one-year PD of 0.8\%, and would repay $30,000 after default.
>
> 1. Which has the larger expected loss in dollars?
> 2. Which has the larger expected loss per dollar lent?
> 3. Which can cost the lender more in a single default?

> [!check]- Answer & Why
>
|  | M | N |
| --- | --- | --- |
| LGD | 25% | 80% |
| Loss if default | $10,000 | $120,000 |
| EL | $500 | $960 |
| EL / EAD | 1.25% | 0.64% |
>
> 1. **N**, because its larger exposure and LGD outweigh its lower PD.
> 2. **M**, because dividing by EAD removes the effect of loan size.
> 3. **N**, by a factor of 12. PD plays no part in this figure.
>
> "Which is riskier?" needs a follow-up: in total, per dollar, or in one bad event?

> [!question] Transfer: a bank deposit  
> A company keeps $900,000 in one bank. Assume deposit insurance covers $250,000. The bank's one-year PD is 0.5%. If it fails, the company eventually gets back 70% of the uninsured amount.
>
> 1. Find the LGD on the whole deposit and the expected loss.
> 2. The company must pay $400,000 in wages next week. The bank fails today, the insured money is available at once, and the rest arrives in a year. Does your expected loss capture the problem?

> [!check]- Answer & Why
>
> 1. A deposit is a debt the bank owes the company, so EAD = $900,000. Recovery is 250,000 + 0.70 × 650,000 = $705,000. The loss is $195,000, so **LGD ≈ 21.7\%**. Expected loss is 0.005 × 195,000 = **$975**.
> 2. **No.** The company has $250,000 available against $400,000 of wages, a shortfall of **$150,000**, even though $455,000 more will arrive later. EL measures money ultimately lost, not whether cash is there when needed. Unless it can borrow or raise the cash elsewhere, the company may miss its own payments.

### Retention Anchors

**Decision trigger.** Whenever someone owes money and might not pay, ask:

1. **How much** is owed at default? (EAD)
2. **How often** does default happen, over what period? (PD)
3. **What fraction** is lost when it does? (LGD)

**Invariants**

$$
LGD = 1 - \text{recovery rate}
$$

$$
\text{loss if default} = EAD \times LGD
$$

$$
EL = PD \times \text{loss if default}
$$

**Error traps**

| Trap | Correction |
| --- | --- |
| "Default means total loss" | Recovery can return part or all of the exposure |
| "Low PD means little can be lost" | PD sets frequency; EAD × LGD sets the size of the hit |
| Using recovery rate where LGD belongs | 40% recovered means 60% lost |
| Treating EL as what one loan will lose | One loan either loses nothing or suffers its default loss |
| Comparing PDs over different periods | Put them on the same period first |
