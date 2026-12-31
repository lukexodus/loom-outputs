## Chapter 0 Synthesis: Pretraining: The Money Toolkit

One story runs through the chapter. **A debt is a dated promise. A rate gives that promise a value today. The value sits on a balance sheet. A loss eats the equity.**

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Debt contract<br/>who owes whom, how much, when"] --> B["Dated payments"]
    R["Interest rate<br/>moves measured in points or bp"] --> D["Compounding and discounting"]
    S["Powers and brackets<br/>small-change shortcut, then check the error"] -.-> D
    B --> D
    D --> V["Present value of the promise"]
    V --> BS["Balance sheet<br/>Equity = Assets - Liabilities"]
    A --> K["Promise may be broken"]
    K --> C["Count the cases<br/>weighted average and worst row"]
    C --> L["Possible losses"]
    L --> BS
    BS --> Q{"Is loss larger than equity?"}
    Q -->|Yes| N["Assets cannot cover what is owed"]
    Q -->|No| O["Cushion survives"]
    O --> H{"Is there enough cash, on time?"}
    H -->|No| F["Cash shortage<br/>forced sales can add losses"]
    H -->|Yes| P["Payments are met"]
    W["Row-by-row rules<br/>end of one period starts the next"] -.-> BS
    W -.-> H
    F --> L
```

Solid arrows show how one thing leads to another. Dotted arrows show a tool you use to work it out.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** percentage points **B:** percentage change | You want the gap between two rates | You want the size of the move compared with where it started | Calling 4% → 6% "a 2% rise" |
| **A:** compounding **B:** discounting | You move money forward in time | You bring a future payment back to today | Multiplying by $(1+r)^n$ when you should divide |
| **A:** exact power **B:** shortcut $1+nx$ | $x$ or $n$ is large, or the money at stake is big | You need a quick estimate and have checked the error | Trusting the shortcut over many years |
| **A:** weighted average **B:** worst row | You ask what happens on average across many cases | You ask whether you can survive a bad case | Treating a small average loss as a small possible loss |
| **A:** equity **B:** cash | You ask whether assets exceed what is owed | You ask whether you can pay today | Assuming positive equity means the bills get paid |
| **A:** fall in value **B:** default | A promise is worth less today | A promised payment is actually broken | Saying a borrower defaulted because rates rose |
| **A:** collateral **B:** repayment | Describing what the lender may seize | Describing money actually returned | Assuming collateral always covers the whole debt |

### Interleaved Practice Set

Try each one on paper before opening the answer.

> [!question] 1. The promise that stayed the same  
> A small bank holds $750,000 in cash and one government promise to pay it $10,000,000 in exactly two years. It owes depositors $9,700,000. The yearly rate used to value the promise rises from 4% to 6%. Treat the deposit amount as unchanged.
>
> a) How big is the rate move in basis points, and as a percentage of the old rate?  
> b) What is the bank's equity before and after?  
> c) Has the government defaulted?

> [!check]- Answer & Why  
> **a)** $6 - 4 = 2$ points $= 200$ bp. Relative to the old rate, $2/4 = 50\%$.
>
> **b)** Divide the future payment by the growth over two years.
>
|  | At 4% | At 6% |
| --- | --- | --- |
| Value of the promise | $9,245,562 | $8,899,964 |
| Cash | $750,000 | $750,000 |
| Total assets | $9,995,562 | $9,649,964 |
| Deposits owed | $9,700,000 | $9,700,000 |
| **Equity** | **$295,562** | **−$50,036** |
>
> The promise lost $345,598, about 3.7% of its value. That is more than the whole cushion.
>
> **c)** No. It still owes $10,000,000 on the same date. Only the value **today** fell.
>
> **Why it matters:** a promise can be kept in full and its holder can still be in trouble.

> [!question] 2. The quick estimate  
> A company borrows $5,000,000 and pays nothing until the end. The debt grows at 425 basis points a year, compounded. A colleague estimates the amount owed as $P(1+nr)$.
>
> How far off is the colleague after 2 years? After 20 years?

> [!check]- Answer & Why  
> First convert: 425 bp $= 4.25\% = 0.0425$.
>
| Years | Exact: $P(1+r)^n$ | Shortcut: $P(1+nr)$ | Amount missed |
| --- | --- | --- | --- |
| 2 | $5,434,031 | $5,425,000 | $9,031 |
| 20 | $11,494,532 | $9,250,000 | $2,244,532 |
>
> **Why:** the shortcut leaves out interest earned on earlier interest. Over 2 years that piece is small, though $9,031 is still real money. Over 20 years it is more than $2 million.

> [!question] 3. The comfortable average  
> A lender has $10,000,000 of loans and $400,000 of equity. Out of 1,000 possible years, it expects these losses after any recoveries:
>
| Years out of 1,000 | Share of loans lost |
| --- | --- |
| 900 | 1% |
| 90 | 4% |
| 10 | 12% |
>
> A manager says: "Our average loss is far below our equity, so we are safe." Test the claim. Ignore interest income.

> [!check]- Answer & Why  
> **Weighted average:**
>
> $$
> \frac{900(1\%) + 90(4\%) + 10(12\%)}{1000} = 1.38\%
> $$
>
> That is $138,000, well below $400,000.
>
> **Worst row:** 12% of $10,000,000 is $1,200,000. Equity becomes $400{,}000 - 1{,}200{,}000 = -800{,}000$.
>
> **Verdict:** the average is correct, but the conclusion is wrong. The loss exceeds the cushion in 10 years out of 1,000. "Rare" tells you how often, not how badly.
>
> Also note that 1.38% is not the most likely result, which is 1%.

### Novel Transfer Challenge

> [!question] The fishing co-op's guarantee  
> A fishing cooperative has this balance sheet:
>
| Assets |  | Liabilities and equity |  |
| --- | --- | --- | --- |
| Cash | $200,000 | Liabilities | $700,000 |
| Buildings and equipment | $800,000 | Equity | $300,000 |
>
> It has also promised a lender: "Each year, if losses on your boat loans exceed $100,000, we pay the part above that." The promise appears on the balance sheet only when a payment falls due.
>
> - **Year 1:** loan losses are $60,000.
> - **Year 2:** loan losses are $250,000. The lender is now nervous and also demands $120,000 of cash as collateral. The co-op still owns this cash but cannot spend it.
> - To raise any missing cash, the co-op must sell equipment at 20% below its recorded value.
>
> a) Write the rule for the yearly payment.  
> b) After Year 2's demands, is the co-op short of equity, short of cash, or both?  
> c) What is its equity after the forced sale?  
> d) The manager had said: "A bad year has a 5% chance, so two in a row is only 0.25%." What is wrong with this?

> [!check]- Answer & Why  
> **a)** The switch is "only the part above":
>
> $$
> \text{payment} = \text{MAX}(\text{loss} - 100{,}000,\ 0)
> $$
>
> Year 1 pays $0. Year 2 pays $150,000.
>
> **b) Short of cash, not equity.**
>
| Year 2 step | Spendable cash | Equity |
| --- | --- | --- |
| Start (carried from Year 1) | $200,000 | $300,000 |
| Pay the guarantee | $50,000 | $150,000 |
| Post $120,000 collateral | **−$70,000** | $150,000 |
>
> The payment is a loss. The collateral is one asset changed into another, so equity does not move. It still uses up cash.
>
> **c)** To raise $70,000 at 80\% of recorded value, the co-op must sell equipment recorded at $70{,}000 / 0.80 = 87{,}500$. The extra loss is $17,500, so equity falls to **$132,500**.
>
> Check: collateral $120,000 + equipment $712,500 − liabilities $700,000 = $132,500.
>
> **d)** Multiplying assumes the two years are unrelated. The same storms, fish stocks or prices may hit year after year, and hit many boats at once. If the years are linked, the chance of two bad ones in a row can be much higher than 0.25%.
>
> **The chapter in one case:** read the promise, write the rule, carry each row forward, then check equity **and** cash.
