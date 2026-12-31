## Pooling and Tranching: Manufacturing AAA

### Advance Organizer

**A concrete case first.** Before 2008, US lenders made many risky home loans, bundled them, and sold slices of the bundles to investors. Many slices carried the top rating, AAA. The US Financial Crisis Inquiry Commission reported that 83% of the mortgage securities Moody's rated triple-A in 2006 were later downgraded (given a lower rating). A downgrade is not the same as a money loss, but it raises the question: how can risky loans produce a top-rated slice at all?

**Goal.** For any loss on a bundle of loans, work out who loses how much, and choose where a slice must start so that it rarely loses.

**Refreshers**

- **Ratings (ch05.it04):** a rating is an opinion about how likely or how costly a default is, not a promise, a market price or a guarantee that you can sell.
- **Common-cause defaults (ch05.it06):** when borrowers share a shock such as a recession, many can default together, so extreme totals become far more likely than under independence.
- **Default arithmetic (ch05.it01):** expected loss = probability of default × loss given default × exposure.

**Three new ideas**

1. **Securitized loan pool:** many loans placed in a separate legal box, which sells investors claims on whatever the loans pay back. Each slice of those claims is called a **tranche**.
2. **Loss waterfall:** the rule giving losses to tranches in a fixed order, lowest-ranked first.
3. **Attachment and detachment points:** the pool loss at which a tranche *starts* losing, and the pool loss at which it is *completely* lost.

**When this applies:** whenever several claimants share one pile of assets in a strict order of who takes losses first.

> [!question] Entry Prediction  
> Three investors fund a $100m pool of loans. Investor A agrees to absorb the first $5m of losses, B the next $10m, and C (who put in $85m) anything beyond that. The pool loses $10m, which is 10%.
>
> Does each investor lose 10% of their money? If not, what fraction does each lose?

> [!check]- Answer & Why  
> No. **A loses 100%** ($5m of $5m), **B loses 50%** ($5m of $10m), and **C loses 0%**.
>
> The tempting step is to share the loss in proportion to size. The agreement instead shares it **in order**. The total is still $10m: nothing vanished, but it landed on particular people.

### Conceptual Why + Worked Example

#### The picture: a flooding tower

Think of the pool as a tower. Each tranche is a group of floors, and the water level is the share of the pool that has been lost.

<!-- tapestry-visual:start id=ch05.it07.v1 -->
![A flooding tower in three sections. The bottom first-loss section is fully underwater, the middle section is half underwater, and the tall senior section is dry.](Attachments/ch05_it07_v1.jpg)
*Loss rises from the bottom: a tranche is untouched until the water passes its sill, and lost once the water reaches its ceiling.*
<!-- tapestry-visual:end id=ch05.it07.v1 -->

**Mapping:** water height is pool loss, a section's sill is its attachment point, and its ceiling is its detachment point. **Where the picture breaks:** real floodwater drains away, but realized loan losses do not. Also, a "dry" tranche can still fall in market price, which the tower cannot show.

#### Why the arithmetic works

The tranches cut the line from 0% to 100% of the pool into pieces that do not overlap and leave no gaps. Every dollar of loss therefore lands in exactly one tranche.

Let $L$ be the pool loss, $A$ the attachment point and $D$ the detachment point, all as **percentages of the original pool**. The tranche's **thickness** is $D-A$.

$$
\text{fraction of tranche lost}=\frac{\min(\max(L-A,\,0),\;D-A)}{D-A}
$$

In words:

- $\max(L-A,0)$ means "how far the water is above the sill, or zero if it is below."
- $\min(\ldots,\,D-A)$ means "but never count more than the tranche's own thickness."

#### Worked example 1: one pool, three loss levels

The pool holds 100 loans of $1m each. Each default loses 50%. The slices are first-loss 0–5%, middle 5–15% and senior 15–100%.

Take 20 defaults:

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Pool loss | $20\% \times 50\% = 10\%$ | Half of each defaulted loan is recovered |
| 2. First-loss | water above sill $10-0=10$, limited to 5, so $5/5=100\%$ | It cannot lose more than it put in |
| 3. Middle | $10-5=5$, so $5/10=50\%$ | Only the part above its sill counts |
| 4. Senior | $10-15<0$, so $0\%$ | Water is below its sill |
| 5. Check | $\$5\text{m}+\$5\text{m}+0=\$10\text{m}$ | Tranche losses must add to pool loss |

The same steps at other levels:

| Defaults | Pool loss | First-loss | Middle | Senior |
| --- | --- | --- | --- | --- |
| 8 | 4% | 80% | 0% | 0% |
| 20 | 10% | 100% | 50% | 0% |
| 40 | 20% | 100% | 100% | 5/85 ≈ 5.9% |

#### Worked example 2: building the senior slice

Each loan here is risky, with a 10% chance of default. If defaults were independent, the chance of more than 30 out of 100 defaulting (enough to reach a 15% sill) would be less than one in a million. But borrowers share an economy. Use this invented model:

| Economy | Probability | Defaults | Pool loss |
| --- | --- | --- | --- |
| Good | 80% | 5 | 2.5% |
| Bad | 15% | 20 | 10% |
| Severe | 5% | 60 | 30% |

The average is still $0.80(5)+0.15(20)+0.05(60)=10$ defaults, and expected pool loss is $5\%$, or $5m.

**Step 1: test the 15% sill.** Only the severe state passes it. The senior slice loses with probability 5%, and then loses $(30-15)/85 \approx 17.6\%$.

**Step 2: set a requirement.** Suppose we want the senior slice to lose with probability at most 1%. (This is our teaching rule, not a rating agency's threshold.) The severe state alone has probability 5%, so the slice must lose nothing even then.

**Step 3: place the sill.** We need $A \ge 30\%$. At exactly 30%, the water only touches the sill.

**Result:** from loans that each default 10% of the time, $70m of the $100m becomes a slice that loses **in none of the three listed states**. That is the "manufacturing": the lower $30m stands in front of it.

**Step 4: find where the risk went.**

| Tranche | Good | Bad | Severe | Expected loss |
| --- | --- | --- | --- | --- |
| First-loss, $5m | $2.5m | $5m | $5m | $3.00m |
| Middle, $10m | 0 | $5m | $10m | $1.25m |
| Upper-middle, $15m (15–30\%) | 0 | 0 | $15m | $0.75m |
| Senior, $70m (30–100%) | 0 | 0 | 0 | 0 |
| **Total** | **$2.5m** | **$10m** | **$30m** | **$5.00m** |

> [!question] Self-check  
> A colleague says, "Pooling and slicing got rid of the risk on $70m." Which number in the table answers this?

> [!check]- Answer & Why  
> The **$5.00m total**. It equals the expected loss of the unsliced pool. The lower $30m now carries all of it, an expected $5/30 \approx 16.7\%$ of its size, against 5% for the pool as a whole. That is why buyers of lower slices demand a wider credit spread. Slicing **moves** losses; it does not remove them.

### Faded Example

A new pool has 200 loans of $1m each, and each default loses 60%. The tranches are first-loss 0–6%, middle 6–12% and senior 12–100%. There are 50 defaults.

> [!question] Fill the gaps
>
> 1. Pool loss: $50 \times \$1\text{m} \times 60\% = \$30\text{m}$, which is **15%** of $200m. *(given)*
> 2. First-loss: water above sill is 15, thickness is 6, so it loses **100%**, or $12m. *(given)*
> 3. Middle: loses ____%, or $____.
> 4. Senior: loses ____%, or $____.
> 5. Conservation check: ____
> 6. Reverse it: how many defaults does it take to bring the water exactly to the senior sill?

> [!check]- Answer & Why  
> 3. **100%, $12m.** The loss of 15% is past the middle ceiling of 12%.  
> 4. **3/88 ≈ 3.4%, $6m.** Only the 3 points above the 12\% sill count, spread over a thickness of 88 points ($176m).  
> 5. $\$12\text{m}+\$12\text{m}+\$6\text{m}=\$30\text{m}$. ✓  
> 6. **40 defaults.** A 12% loss is $24m, and each default costs $0.6m, so $24/0.6=40$. The sill is a level of **money lost**, not a default rate: 12% loss corresponds to 20% of loans defaulting.

### Boundary Conditions & Failure Modes

**1. Mixing up default rate and loss.** $A$ and $D$ are compared with pool **loss**. Recovery sits between the two. Lower recovery raises the water even if the number of defaults is unchanged.

**2. Forgetting that losses accumulate.** Compare the sill with total losses to date, not with this year's losses alone.

**3. Treating "zero in the listed states" as zero risk.** The states are assumptions. If 80 of the original 100 loans default, pool loss is 40% and the 30–100% senior slice loses $10/70 \approx 14\%$. A top letter mainly says losses are expected to be rare or small. It does not set a limit on how large they can be.

**4. Treating "no loss yet" as "holder is safe."** Suppose a firm buys the $70m senior slice with $1.4m of its own money and $68.6m of overnight repo (a 2% haircut).

- The price falls just 1%, to $69.3m. Equity drops to $0.7m, although no loan loss has reached the slice.
- The lender raises the haircut to 10% and will now lend only $62.37m.
- The firm must find $6.23m at once. If it cannot, it must sell.
- If the forced sale fetches less than 98% of the original $70m, the proceeds cannot repay $68.6m. The firm is **insolvent**.

In a panic, a funding problem can create the solvency problem. A downgrade can add pressure if some holders are required to sell.

**5. Using the skeleton as the full contract.** Real deals can include spare interest income that absorbs some losses, fees, and rules that change who gets paid as conditions worsen. Read those before applying the simple waterfall.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem  
> A $500m pool has 500 loans of $1m each, with loss given default of 40%. The tranches are junior 0–4%, middle 4–14% and senior 14–100%.
>
| State | Probability | Default rate |
| --- | --- | --- |
| Calm | 85% | 4% |
| Stress | 12% | 20% |
| Severe | 3% | 50% |
>
> (a) Find each tranche's fractional loss in each state.  
> (b) Find each tranche's expected dollar loss and check the total.  
> (c) What is the lowest senior attachment point that keeps its chance of any loss at or below 1%?

> [!check]- Answer & Why  
> **(a)** Pool loss = default rate × 40%, giving 1.6%, 8% and 20%.
>
| Tranche | Calm | Stress | Severe |
| --- | --- | --- | --- |
| Junior ($20m) | 40% | 100% | 100% |
| Middle ($50m) | 0% | 40% | 100% |
| Senior ($430m) | 0% | 0% | 6/86 ≈ 7.0% |
>
> **(b)**
>
> - Junior: $0.85(8)+0.12(20)+0.03(20)=\$9.8\text{m}$
> - Middle: $0.12(20)+0.03(50)=\$3.9\text{m}$
> - Senior: $0.03(30)=\$0.9\text{m}$
> - Total: **$14.6m**, which matches the pool: $500 \times (0.85\times1.6\%+0.12\times8\%+0.03\times20\%) = 500 \times 2.92\%$.
>
> **(c) 20%.** The severe state has probability 3%, above the 1% limit, so the senior slice must not lose in it. The sill must be at least the severe pool loss. The senior slice then shrinks from $430m to $400m: more safety means less of the pool qualifies.

> [!question] Transfer: a bank as a tower  
> A bank has $100bn of loans, funded by $86bn of deposits, $6bn of junior bonds (repaid only after depositors) and $8bn of equity. Loan losses reach $11bn.
>
> (a) Who loses what?  
> (b) Depositors have lost nothing. Why might uninsured depositors still run, and how could that change the answer?

> [!check]- Answer & Why  
> **(a)** The order is equity 0–8%, junior bonds 8–14%, deposits 14–100%. Equity loses all $8bn. Junior bonds lose $3bn, or 50%. Deposits lose nothing.
>
> **(b)** Only $3bn of cushion is left in front of them. If they fear further losses, leaving early is sensible. A run can force the bank to sell loans below their previous value. If those sales add more than $3bn of losses, the water reaches the deposits. The waterfall tells you **who takes a given loss**; it does not fix **how large the loss will be**, especially during forced selling.

### Retention Anchors

**Decision triggers**

- You see "first loss", "senior", "subordinated" or "ranks behind": draw the tower.
- You are given defaults: convert to pool loss **before** looking at tranches.
- You want a safer slice: raise its attachment point, and accept a smaller slice.

**Invariants**

- Tranche dollar losses add up to the pool loss in every state, and so in expectation (in this simplified structure).
- A tranche loses nothing at or below $A$ and everything at or above $D$.

**Error traps**

- "Every tranche loses the pool percentage." Losses go in order, not in proportion.
- "Slicing destroyed the risk." It reassigned the risk.
- "AAA means it cannot lose much." A rating is not a limit on loss.
- "No credit loss means no danger." Price falls and short-term funding can sink a holder first.

**Next:** ch05.it08 looks more closely at why a AAA slice can behave very differently from what its letter suggests.
