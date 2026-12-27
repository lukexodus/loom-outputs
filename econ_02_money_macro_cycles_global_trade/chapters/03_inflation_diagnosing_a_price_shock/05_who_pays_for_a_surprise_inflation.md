## Who Pays for a Surprise Inflation?

### Advance Organizer

So far in this chapter you have diagnosed where a price shock comes from and how it can persist. The last unit showed that expected inflation gets written into wage demands and price setting, which can keep inflation going.

This unit asks a different question: **when prices jump, who ends up with more buying power, and who with less?** "Inflation was 7%" does not answer that. You also need to know what each person had already agreed to.

One refresher: an IOU is a promise to pay a set amount later, usually with interest. It can be paid, renewed (rolled over), or broken (default).

**The episode.** In late 2020, forecasters expected US consumer prices to rise about 2% a year. Instead, the Consumer Price Index rose 7.0% during 2021 and 6.5% during 2022 (December to December).

> [!question] Entry Prediction  
> At the end of 2020, four parties have these arrangements:
>
> 1. A family has a fixed-rate mortgage (a home loan whose interest rate is locked, so the payment in dollars does not change).
> 2. An investor is owed those mortgage payments.
> 3. A worker has signed a contract giving a 2% raise in each of the next two years.
> 4. The government already owes money on long-term bonds (IOUs that can be resold) with fixed payments.
>
> Compared with what each expected, who gains and who loses from the 2021–22 price rise? Write down four answers.

> [!check]- Answer & Why
>
> 1. **Family: gains on the loan.** It hands over the same dollars, but each dollar buys less than expected.
> 2. **Investor: loses.** The investor receives those same weakened dollars.
> 3. **Worker: loses.** Pay was locked to rise about 4% over two years while prices rose about 14%.
> 4. **Government: gains on that existing debt.** It repays in dollars that buy less. Its overall budget depends on other things too.
>
> If you answered "everyone loses," hold on to that answer. The rest of the unit tests it.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One payment

Take a hypothetical family in that episode with a monthly mortgage payment of $1,000. Look at the payment due in December 2022.

A price index with December 2020 = 100 compounds like this:

|  | Dec 2020 | Dec 2021 | Dec 2022 |
| --- | --- | --- | --- |
| Expected (2% a year) | 100 | 102 | 104.04 |
| Actual | 100 | 107 | 113.955 |

To find what $1,000 is worth in December 2020 buying power, divide by the index over 100:

| December 2022 payment | Dollars paid | Value in 2020 buying power |
| --- | --- | --- |
| What both sides expected | $1,000 | $961.17 |
| What happened | $1,000 | $877.54 |
| Difference | $0 | $83.63 |

The contract was honored to the cent. Yet the family gave up about $84 less buying power than planned, and the investor received about $84 less. That is 8.7% less than both had counted on.

#### Step 2: The structure

```mermaid
flowchart TD
    A["Contract locks a dollar amount<br/>based on expected inflation"] --> B{"Actual inflation compared<br/>with expected"}
    B -->|Higher| C["Each locked dollar<br/>buys less than planned"]
    B -->|Equal| D["No unplanned transfer"]
    B -->|Lower| E["Each locked dollar<br/>buys more than planned"]
    C --> F["Payer gains<br/>Receiver loses"]
    E --> G["Receiver gains<br/>Payer loses"]
```

#### Step 3: The rule

Three ideas carry the whole unit.

- **Expected versus unexpected inflation.** Expected inflation is what people built into their agreements. Unexpected (surprise) inflation is actual minus expected. It can be positive or negative.
- **Real debt burden.** The buying power a borrower must give up to repay. How heavy that *feels* also depends on the borrower's income.
- **Purchasing-power redistribution.** Buying power moves from one party to another even though the dollar terms never change.

Let $N$ be the locked dollar amount, $\pi^e$ the expected total price rise over the period, and $\pi$ the actual rise, both written as decimals:

$$
\text{Buying power moved from receiver to payer} = \frac{N}{1+\pi^e} - \frac{N}{1+\pi}
$$

A positive result means the payer gains. A negative result means the receiver gains.

To diagnose anyone, ask three questions:

1. Which amounts are locked in dollars?
2. For each one, are they paying it or receiving it?
3. Did inflation come in above or below what was expected when it was locked?

Then add up all of that person's positions.

#### Worked Example

Ana lends Ben $10,000 for one year. Both expect 3% inflation and agree on 8% interest. Inflation turns out to be 10%.

| Step | Calculation | Why this step |
| --- | --- | --- |
| Find the locked amount | 10,000 × 1.08 = $10,800 | The contract fixes dollars |
| Value it as planned | 10,800 / 1.03 = $10,485 | This is what both thought they were agreeing to |
| Value it as it happened | 10,800 / 1.10 = $9,818 | This is what the dollars can actually buy |
| Compare | 10,485 − 9,818 = $667 | The gap is the surprise transfer |

Ben gains $667 of buying power and Ana loses it. Ana also gets back less buying power ($9,818) than she lent ($10,000), despite charging 8%.

> [!question] Faded Example  
> Lee lends Sam $5,000 for one year at 9%. Both expect 4% inflation. Inflation turns out to be 1%.
>
> - Locked repayment: $5,450
> - Value as planned: ____
> - Value as it happened: ____
> - Who gains, and by how much?

> [!check]- Answer & Why
>
> - As planned: 5,450 / 1.04 = $5,240
> - As it happened: 5,450 / 1.01 = $5,396
> - **Lee (the lender) gains about $156** and Sam loses it.
>
> Prices still rose, but by *less* than expected. Sam agreed to a repayment sized for dollars that would weaken more than they did.

### First-Principles Mechanism & Misconceptions

#### Why only the surprise moves money between contract partners

Contracts usually name a number of dollars, not a basket of goods. Inflation changes what that number buys.

If both sides see inflation coming, they can change the number *before signing*. A lender asks for a higher interest rate and a worker asks for a bigger raise. Once the contract is signed, a surprise cannot be priced in.

In a two-party contract, the borrower's liability is the lender's asset. So the buying power one side gains from the surprise is exactly what the other side loses.

#### Boundary conditions

| Arrangement | Effect of surprise high inflation |
| --- | --- |
| Index-linked (the payment rises automatically with the price index) | Little or no transfer, if the adjustment is full and prompt |
| Floating-rate loan (the interest rate resets periodically) | If rates rise, the borrower loses part or all of the gain |
| Short-term debt that must be rolled over | The gain lasts only until renewal, when new terms can reflect new expectations |
| Borrower defaults | The lender loses through non-payment as well |
| Debt written in a foreign currency | Home-country inflation does not shrink the amount owed |
| Cash | Loses buying power even when inflation is expected, because a banknote cannot be renegotiated |

#### Misconception 1: "Inflation hurts everyone equally"

> [!question] Predict  
> Prices are 10% higher than everyone expected (they expected no change).
>
> - **Rosa** gets a fixed $3,000 monthly pension, holds $20,000 in cash, and owes nothing.
> - **Marco** gets a 10% raise, owes $100,000 at a fixed rate, and holds almost no cash.
>
> Are they hurt equally?

> [!check]- Answer & Why  
> **No.**
>
> - Rosa's pension now buys what $2,727 used to, and her cash what $18,182 used to. She loses on both.
> - Marco's pay keeps pace with prices. His $100,000 debt is now equal to $90,909 in old buying power, a gain of $9,091.
>
> **Repair:** the inflation rate is shared, but the effect is not. It depends on each person's locked payments and receipts. Marco's gain is a lighter debt, not new cash in his pocket.

#### Misconception 2: "Inflation makes fixed-rate debts heavier for borrowers"

It feels true because groceries cost more while the loan payment still has to be made.

> [!question] Predict  
> Jo earns $4,000 a month and pays $1,000 on a fixed-rate loan. Prices rise 10% by surprise (0% was expected), and Jo's pay does **not** change. Jo is clearly worse off. Did the debt cause it?

> [!check]- Answer & Why  
> **No.** Split the change into two parts, measured in old buying power:
>
| Position | Before | After | Effect on Jo |
| --- | --- | --- | --- |
| Pay received | $4,000 | $3,636 | −$364 |
| Loan paid | $1,000 | $909 | +$91 |
| Left over | $3,000 | $2,727 | −$273 |
>
> The loan became **lighter**. The damage came from pay that was stuck while prices rose.
>
> **Repair:** separate the debt from the income. If Jo's pay had risen 10% to $4,400, the payment would have fallen from 25% of pay to about 22.7%.

#### A government is not simply a big household

The same repayment rule applies to both. What differs is the rest of the balance.

Suppose a government owes 60 and the country's gross domestic product (GDP) is 100. Debt is 60% of GDP. If prices rise 10% with the same output, GDP in current money becomes 110, and the old debt is about 54.5% of it, before counting any new borrowing.

Tax collections also tend to rise as prices and money incomes rise. A household's pay may stay stuck.

The government's advantage shrinks if its bonds are index-linked, short-term, or owed in foreign currency, or if its spending rises with prices. Its gain on old fixed-rate debt is also a loss to whoever holds that debt, including savers and pension funds.

### Contrasting Cases

Each of the first three rows is a $1,000 payment due in one year. Values are in signing-day buying power.

| Case | Expected | Actual | Planned value | Received value | Winner |
| --- | --- | --- | --- | --- | --- |
| A: upside surprise | 2% | 10% | $980 | $909 | Payer |
| B: high but expected | 10% | 10% | $909 | $909 | Neither |
| C: downside surprise | 10% | 2% | $909 | $980 | Receiver |

- **B shows** that high inflation alone does not create a surprise transfer. The contract was built for it.
- **C shows** that positive inflation can still hurt borrowers if it falls short of what they planned for.
- **Non-example:** an index-linked bond during case A. The dollar payment rises along with prices, so its buying power is preserved. Inflation happens, but the redistribution between issuer and holder does not.

For wages, apply the same test. A fixed 2% raise in the 2021–22 episode left the worker with about 8.7% less buying power than planned. A later catch-up raise can restore the wage *level*, but it does not return what was lost in the meantime unless back pay is included.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why a fully expected inflation does not move buying power from a lender to a borrower, while a surprise does.

> [!check]- Answer & Why  
> Expected inflation can be written into the interest rate before signing, so the dollar repayment is already sized for it. A surprise arrives after the dollar amount is locked. The same dollars then buy more or less than both sides planned.

> [!question] 2. Discrimination  
> Who gains or loses in each?
>
> - (a) A school has a three-year fixed-fee meal contract, and inflation jumps above expectations.
> - (b) A retiree's pension is fully and promptly index-linked, and inflation jumps.
> - (c) A student has a fixed-rate loan, and inflation comes in below expectations.
> - (d) A saver keeps cash at home, and inflation is exactly as expected.

> [!check]- Answer & Why
>
> - (a) **The school gains and the caterer loses.** The school pays locked dollars that have weakened.
> - (b) **Essentially no change.** The payment moves with prices.
> - (c) **The student loses and the lender gains.** Repayment dollars are stronger than planned.
> - (d) **The saver loses buying power.** No surprise is needed, because cash earns nothing and its face value cannot adjust.

> [!question] 3. Novel transfer  
> In another country, everyone expects 8% inflation. The government borrows $100 for one year and promises to repay $110. It also signs an 8% raise for teachers. Inflation turns out to be 3%. Who gains, who loses, and roughly how much?

> [!check]- Answer & Why
>
> - **Bondholders gain.** The $110 was expected to be worth 110 / 1.08 = $101.85 and is actually worth 110 / 1.03 = $106.80. That is about $4.95 per $100 borrowed.
> - **Teachers gain.** Their buying power rises 1.08 / 1.03 − 1, or about 4.9%, when they had planned on no change.
> - **The government loses on both,** as borrower and as employer. Its tax collections may also grow less than it planned, because prices rose less.
>
> Inflation was still positive. What matters is that it was lower than expected.

> [!question] 4. Spiral link: compounding and real values  
> A fixed $1,000 is due in three years. At signing, inflation was expected to be 5% a year. It runs at 10% a year. How much buying power moves, and to whom?

> [!check]- Answer & Why
>
> - Expected price factor: 1.05³ = 1.157625, so the planned value is $863.84.
> - Actual price factor: 1.10³ = 1.331, so the received value is $751.31.
> - **About $113 moves to the payer.**
>
> Compound the price index each year. Adding 5 + 5 + 5 or 10 + 10 + 10 misses the increases on earlier increases.

### Retention Anchors

**Primitives**

- Surprise inflation = actual inflation − expected inflation.
- Real value = dollar amount ÷ (price index ÷ 100).
- Real debt burden = buying power given up to repay.

**Causal edges**

- Inflation above expectations → locked dollars weaken → payers gain, receivers lose.
- Inflation below expectations → locked dollars stay stronger than planned → receivers gain, payers lose.
- Index-linking or repricing → less redistribution.
- Net effect on a person = the sum of all their locked and adjusting positions.

**Refuted misconceptions**

- ✗ "Inflation hurts everyone equally." Contracts and holdings decide the split.
- ✗ "Inflation makes fixed-rate debt heavier." It lightens the debt in buying-power terms, though stuck income can still squeeze the borrower.
- ✗ "A government's debt behaves just like a household's." The repayment arithmetic is shared, but taxes, spending, and debt terms change the overall result.
