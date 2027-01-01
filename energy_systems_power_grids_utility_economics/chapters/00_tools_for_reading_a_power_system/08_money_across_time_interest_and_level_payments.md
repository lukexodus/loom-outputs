## Money Across Time: Interest and Level Payments

### Advance Organizer

**Goal.** A blackout hits a town. Afterwards, a clinic proposes a $10,000 backup battery, paid for with borrowed money. You will work out **the equal yearly amount that pays back the $10,000 with interest**.

**What you bring:**

- **Percentage chains:** a chain of percentage changes is a chain of multiplications.
- **Costs and choices:** using money for one thing means giving up what else it could have done (its opportunity cost).
- **Rearranging:** you can solve a single equation for one unknown.

**When this procedure applies:** money is spent now and recovered later, as with a power plant, a battery, a power line or a home solar system.

**Three words first:**

- **Interest** is the price of using someone's money for a period.
- The **interest rate** $r$ is that price as a fraction of the amount owed, so 8% per year means $r = 0.08$.
- **Capital** is money tied up in something long-lasting, such as the battery.

> [!question] Entry Prediction  
> The clinic borrows $10,000 at 8\% per year. It reasons, "Five years, so $10,000 ÷ 5 = $2,000 a year." After five such payments, how much is still owed: nothing, a few hundred dollars, or thousands?

> [!check]- Answer & Why  
> **$2,960.08 is still owed.** In year 1 the interest is 8\% of $10,000, or $800. Only $2,000 − $800 = $1,200 of the first payment reduces the debt. Dividing by 5 repays the borrowed amount but ignores the price of having borrowed it.

---

### Conceptual Why + Worked Example

#### Part 1: Money grows by multiplying

Lend $1,000 at 8% and leave everything in. Each year's interest is figured on the **new** balance, including earlier interest. This is **compound interest**.

| Year | Start ($) | Interest at 8\% ($) | End ($) |
| --- | --- | --- | --- |
| 1 | 1,000.00 | 80.00 | 1,080.00 |
| 2 | 1,080.00 | 86.40 | 1,166.40 |
| 3 | 1,166.40 | 93.31 | 1,259.71 |

Each row multiplies by $1.08$ (the original 100% plus 8%). This is a reinforcing loop: a bigger balance earns more interest, which makes the balance bigger.

A small raised number, called a **power**, says how many copies to multiply: $1.08^3 = 1.08 \times 1.08 \times 1.08$. On a calculator, use the `^` or $y^x$ key. So an amount $P$ today grows in $n$ years to a future amount $F$:

$$
F = P(1+r)^n
$$

After 10 years, $1,000 becomes $1{,}000 \times 1.08^{10} = \$2{,}158.92$. Adding a flat $80 ten times would give only $1,800.

#### Part 2: Run it backwards

**Present value** ($PV$) is what a future amount is worth today: the sum you would need now to grow into it. Rearrange the growth equation to solve for the starting amount:

$$
PV = \frac{F}{(1+r)^n}
$$

At 8%, $1,000 arriving in ten years is worth $1{,}000 / 1.08^{10} = \$463.19$ today. A dollar in ten years is **not** worth a dollar today, even if prices never change, because today's dollar could be earning in the meantime.

> [!question] Quick Check  
> At 8%, would you rather have $600 today or $1,000 in ten years?

> [!check]- Answer & Why  
> **$600 today.** The later $1,000 is worth only $463.19 now. Seen the other way, $600 grows to $600 \times 2.1589 = \$1{,}295.35$ in ten years, which beats $1,000. Compare amounts only after moving them to the **same date**.

#### Part 3: The clinic's yearly charge

We want one payment $A$, the same every year, that leaves exactly zero owed after year 5. This is the **level annual payment**.

The debt is a stock. Interest flows in, and the payment flows out.

```mermaid
flowchart LR
    I["Interest this year<br/>r × balance"] -->|adds to| B["Debt balance<br/>(stock)"]
    B -->|bigger balance, bigger interest| I
    B -->|reduced by| A["Level payment A<br/>(outflow)"]
```

So every year follows one rule, with payment at the **end** of the year:

$$
\text{new balance} = \text{old balance} \times (1+r) - A
$$

**Step 1. Apply the rule without knowing $A$.** We keep $A$ as a letter so we can solve for it at the end.

| End of year | Balance |
| --- | --- |
| 0 | $P$ |
| 1 | $P(1+r) - A$ |
| 2 | $P(1+r)^2 - A(1+r) - A$ |
| 3 | $P(1+r)^3 - A(1+r)^2 - A(1+r) - A$ |
| 5 | $P(1+r)^5 - A \times S$ |

Here $S = 1 + (1+r) + (1+r)^2 + (1+r)^3 + (1+r)^4$.

*Reading the pattern:* the first term is the debt if you never paid. The second is what your payments have grown to, since an early payment also saves you later interest.

**Step 2. Demand a zero balance**, because "repaid" means exactly that.

$$
0 = P(1+r)^5 - A \times S \quad\Rightarrow\quad A = \frac{P(1+r)^5}{S}
$$

**Step 3. Put in the numbers.**

- $S = 1 + 1.08 + 1.1664 + 1.259712 + 1.360489 = 5.866601$
- $P(1+r)^5 = 10{,}000 \times 1.469328 = 14{,}693.28$
- $A = 14{,}693.28 / 5.866601 = \$2{,}504.56$

**Step 4. Find a shortcut for long periods**, so you never add 30 terms. Multiply $S$ by $(1+r)$ and subtract $S$. All the middle terms cancel, leaving $rS = (1+r)^n - 1$. Substituting for $S$ gives:

$$
A = P \times \frac{r(1+r)^n}{(1+r)^n - 1}
$$

The fraction is called the **capital recovery factor**: the yearly charge per dollar invested. Here it is about $0.2505$.

**Step 5. Check with the balance table**, because it exposes mistakes the formula hides.

| Year | Start ($) | Interest ($) | Payment ($) | Debt reduced by ($) | End ($) |
| --- | --- | --- | --- | --- | --- |
| 1 | 10,000.00 | 800.00 | 2,504.56 | 1,704.56 | 8,295.44 |
| 2 | 8,295.44 | 663.64 | 2,504.56 | 1,840.92 | 6,454.52 |
| 3 | 6,454.52 | 516.36 | 2,504.56 | 1,988.20 | 4,466.32 |
| 4 | 4,466.32 | 357.31 | 2,504.56 | 2,147.25 | 2,319.07 |
| 5 | 2,319.07 | 185.53 | 2,504.56 | 2,319.03 | 0.04 |

The leftover 4 cents comes from rounding, so the last payment would be $2,504.60. The payment stays level while its **mix** changes: interest shrinks and debt reduction grows.

**Second check.** The present values of the five payments, $A/1.08$ through $A/1.08^5$, are 2,319.04, 2,147.26, 1,988.20, 1,840.93 and 1,704.56. They total $9,999.99, which is the amount borrowed apart from rounding.

---

### Faded Example

A farm buys a $6,000 pump battery, borrowed at 10% for 3 years. Fill in every **?** before opening the key.

1. $S = 1 + 1.10 + \; ? = \; ?$
2. $P(1+r)^3 = 6{,}000 \times 1.331 = 7{,}986$
3. $A = \; ?$
4. Complete the table:

| Year | Start ($) | Interest ($) | Payment ($) | End ($) |
| --- | --- | --- | --- | --- |
| 1 | 6,000.00 | 600.00 | ? | ? |
| 2 | ? | ? | ? | ? |
| 3 | ? | ? | ? | ? |

> [!question] Faded Steps  
> What are $S$, $A$ and the three year-end balances? Why must the last balance be zero?

> [!check]- Answer & Why  
> $S = 1 + 1.10 + 1.21 = 3.31$, and $A = 7{,}986 / 3.31 = \$2{,}412.69$.
>
| Year | Start ($) | Interest ($) | Payment ($) | End ($) |
| --- | --- | --- | --- | --- |
| 1 | 6,000.00 | 600.00 | 2,412.69 | 4,187.31 |
| 2 | 4,187.31 | 418.73 | 2,412.69 | 2,193.35 |
| 3 | 2,193.35 | 219.34 | 2,412.69 | 0.00 |
>
> The last balance is zero because that is the condition used to solve for $A$. A large positive remainder would mean the payment is too small. A large negative one would mean it is too big. The third term of $S$ is $1.10^2$, not $1.10^3$, because the final payment has had no time to grow.

---

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| $r = 0$ | The formula divides zero by zero | Use $A = P/n$; only here is plain division right |
| Rate changes between years | One formula no longer fits | Build the table year by year |
| Monthly payments | Yearly $r$ and $n$ do not match | Use the monthly rate and the number of months, as the contract defines them |
| Payments at the **start** of each year | Each arrives one year earlier | Divide $A$ by $(1+r)$ |
| Equipment can be sold at the end | You would recover too much | Subtract the sale's present value from $P$ first |
| Prices rise over time | A level payment buys less each year | State whether the rate already allows for rising prices |

#### What the yearly charge does not tell you

It recovers the investment and its interest, nothing more. It leaves out fuel and upkeep, and it does not show whether the equipment can deliver power when it is needed. Once the money is borrowed, the charge is a **fixed cost**, owed whether the battery is used or sits idle.

#### Where an incentive can hide

Suppose a power company borrows at 8% but is permitted to collect from customers a level charge figured at **10%** on whatever it invests over five years.

- On $10,000 it collects $2,637.97 a year, although repaying its own loan takes $2,504.56.
- The extra $133.41 a year has a present value at 8\% of about $533.
- On $20,000 the gain doubles to about $1,065.

Under this arrangement, spending more earns more, so there is no reward for doing the job with less capital. If the permitted rate equalled the borrowing rate, that gain would vanish.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> After a blackout stops its water pumps, a town borrows $50,000 at 7% for backup equipment, to be repaid in 4 level yearly payments. Find the payment and prove it with a balance table.

> [!check]- Answer & Why  
> $1.07^4 = 1.310796$, so
>
> $$
> A = 50{,}000 \times \frac{0.07 \times 1.310796}{0.310796} = \$14{,}761.41
> $$
>
| Year | Start ($) | Interest ($) | End ($) |
| --- | --- | --- | --- |
| 1 | 50,000.00 | 3,500.00 | 38,738.59 |
| 2 | 38,738.59 | 2,711.70 | 26,688.88 |
| 3 | 26,688.88 | 1,868.22 | 13,795.69 |
| 4 | 13,795.69 | 965.70 | −0.02 |
>
> The 2-cent overshoot is rounding. Total payments are $59,045.64. Simple division would give $12,500 a year and leave the debt unpaid.

> [!question] Transfer: Two Offers  
> A supplier offers the same storage unit two ways: **$30,000 today**, or **$7,500 at the end of each year for 5 years**. Money costs you 9% per year. Which is cheaper? Would your answer change at 5%?

> [!check]- Answer & Why  
> Move everything to today. The present value of the payments is the level payment formula rearranged to solve for $P$:
>
> $$
> P = A \times \frac{(1+r)^n - 1}{r(1+r)^n}
> $$
>
> - **At 9%:** $7{,}500 \times 3.8897 = \$29{,}172$. The yearly payments are cheaper.
> - **At 5%:** $7{,}500 \times 4.3295 = \$32{,}471$. Paying today is cheaper.
>
> Adding $5 \times 7{,}500 = \$37{,}500$ and comparing it with $30,000 mixes money from different dates. At 9% that gives the wrong choice. The interest rate is part of the answer, so a proposal that hides it cannot be judged.

---

### Retention Anchors

**When to reach for each tool**

| You see | You do |
| --- | --- |
| Money now, asked about later | Multiply by $(1+r)^n$ |
| Money later, asked about now | Divide by $(1+r)^n$ |
| One sum now, equal yearly recovery | Apply the capital recovery factor |
| Unequal amounts or changing rates | Build the table |

**Invariants (always true for a level repayment with $r > 0$)**

- The final balance is zero.
- The present values of all payments add up to the amount invested.
- $A$ is larger than $P/n$.
- Interest is charged on what is **still owed**.

**Error traps**

- Treating dollars from different years as equal.
- Spreading a cost by dividing it by $n$.
- Entering 8% as $8$ instead of $0.08$.
- Mixing yearly rates with monthly periods.
- Reading the yearly capital charge as the whole cost of supplying power.
