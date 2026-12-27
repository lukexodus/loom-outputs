# Econ 02 - Money, Macro Cycles & Global Trade

## Syllabus

### Pretraining: Tools for Reading an Economy
- Reading a Headline: Percent, Percentage Points, and Shares
- What Money Buys: Indexes, Compounding, and Real Values
- Reading a Graph Without Fooling Yourself
- How a Price Forms: Supply and Demand
- Tubs and Taps: Stocks and Flows
- Two Sides of Every Claim: Balance Sheets
- IOUs Over Time: Interest, Rollover, and Default

### Where Money Comes From
- The Northern Rock Queues (2007): What Is in Your Account?
- The Loan That Creates Its Own Deposit
- Paying Across Banks: Reserves and Settlement
- What Stops Banks Lending Without Limit?
- Silicon Valley Bank 2023: Short of Cash or Short of Value?

### Spending, Income, and the Business Cycle
- 2008–09: When Lending Stalls and Spending Falls
- Spending Is Income: Building GDP from Transactions
- The Multiplier and the Paradox of Thrift
- Potential Output and the Output Gap
- Drawing the Episodes: Aggregate Demand and Supply
- Government Budgets as a Demand Lever

### Inflation: Diagnosing a Price Shock
- The Basket Behind the Headline (2021–22)
- The 1960s Boom: Demand-Pull and the Phillips Curve
- Stagflation: The 1973 and 1979 Oil Shocks
- Expectations and the Wage–Price Loop
- Who Pays for a Surprise Inflation?
- Hyperinflation: Zimbabwe 2007–08 and Venezuela

### Central-Bank Decisions and Transmission
- Volcker 1979–82: Breaking Inflation at a Price
- How a Policy Rate Actually Gets Set
- From Policy Rate to Prices: Transmission Channels
- Real Rates, Policy Stance, and Long Lags
- At the Lower Bound: Quantitative Easing and Tightening
- Reading a Central-Bank Decision Unaided

### The Balance of Payments
- Two Long Deficits: Australia and Pre-2010 Greece
- The Balance-of-Payments Ledger
- Saving, Investment, and the External Balance
- From Flows to Fragility: The Foreign Asset Position
- Sri Lanka 2022: When Foreign Exchange Runs Out

### Exchange-Rate Regimes and Currency Crises
- Black Wednesday 1992: What Was Britain Defending?
- Defending a Line: Reserves, Rates, and Limits
- Money Chasing Returns: Interest Parity
- Real Exchange Rates and Pass-Through
- Float, Peg, or Union: The Impossible Trinity
- Thailand 1997: When a Peg Breaks
- Argentina 2001–02: Adjusting Without a Currency Lever

### Tariffs, Trade Transmission, and Trade Rules
- The 2018–19 Tariff War: Steel, Soybeans, Retaliation
- Why Trade Pays, and Who Loses
- Tariff Transmission: Prices, Supply Chains, and Output
- Why Tariffs Often Miss the Trade Deficit
- India at the WTO: Testing a Balance-of-Payments Defense
- Surcharge as Stand-In Devaluation: 1971 and Ecuador 2015

### Sovereign Debt, IMF Rescues, and Transfer
- Greece and Japan: Big Debts, Different Fates
- Debt Dynamics: Interest, Growth, and the Primary Balance
- Debt Spirals: Euro Crisis 2010–12 and UK Gilts 2022
- IMF Programs: Financing Versus Adjustment
- A Diagnostic Protocol for Any Macro Episode
- Capstone: Four Unseen Dossiers

---

# Pretraining: Tools for Reading an Economy

## Reading a Headline: Percent, Percentage Points, and Shares

## Reading a Headline: Percent, Percentage Points, and Shares

### Advance Organizer

**Goal.** Take a headline you have never seen and turn it into correct numbers without help.

**What you need.** Decimals and fractions. Percent means "per hundred", so $6\% = \frac{6}{100} = 0.06$.

**When this applies.** Use it whenever a headline says something *rose*, *fell*, is a *share of* something, or is measured *relative to* something.

| Tool | Question it answers |
| --- | --- |
| **Percent change** | How big is the move compared with where it started? |
| **Percentage points** | How far apart are two percentages? |
| **Share of a total** | How big is the part compared with the whole? |

> [!question] Entry Prediction  
> Decide both before reading on.
>
> 1. A central bank (the institution that manages a country's money) moves its main rate from 4% to 6%. A headline calls this "a 2% increase". Is that right?
> 2. A currency loses 50% of its value, then gains 50%. Is it back where it started?

> [!check]- Answer & Why
>
> 1. **No.** It is a rise of 2 *percentage points*, which is a 50% increase, because the added 2 is half of the starting 4. A true 2% increase would take 4% only to 4.08%.
> 2. **No.** Start at 100. Losing half leaves 50. Gaining half *of 50* adds 25, giving 75. The two 50%s are measured from different starting values.

### Conceptual Why + Worked Example

#### Why we divide by the starting value

A $1 rise on a $2 coffee is a big jump. A $1 rise on $1,000 of rent is barely noticeable. The change is the same, but its size *relative to the start* is very different.

So we ask what fraction of the starting value the change is, then express it per hundred:

$$
\text{percent change} = \frac{\text{new} - \text{start}}{\text{start}} \times 100
$$

The coffee rose $\frac{1}{2} \times 100 = 50\%$. The rent rose $\frac{1}{1000} \times 100 = 0.1\%$. A negative answer means a fall.

Rearranged to find the new value, with $p$ as the percent change:

$$
\text{new} = \text{start} \times \left(1 + \frac{p}{100}\right)
$$

#### Choosing the tool

```mermaid
flowchart TD
  H["Number in a headline"] --> Q1{"Is one amount being sized against another amount?"}
  Q1 -- Yes --> S["Share or ratio: top ÷ bottom × 100"]
  Q1 -- No --> Q2{"Did something move from a start value to a new value?"}
  Q2 -- Yes --> Q3{"Were the values already percentages?"}
  Q3 -- No --> PC["Percent change: change ÷ start × 100"]
  Q3 -- Yes --> PP["Gap: new minus start, in percentage points"]
  Q3 -- Yes --> REL["Relative move: gap ÷ start × 100, in percent"]
```

When the values are already percentages, **both** readings are valid. They answer different questions, so the unit you state matters.

#### Worked example 1: a currency defence

Britain had promised to keep the price of its currency, the pound, within a set range against other European currencies. Such a promise is called a **currency peg**. On 16 September 1992, "Black Wednesday", the pound was under heavy pressure. To defend it, the Bank of England (Britain's central bank) raised its main rate from 10% to 12%. For now, treat a "rate" as a number quoted in percent. What it does to an economy comes later.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Identify the values | start = 10%, new = 12% | Both are already percentages, so two readings exist |
| 2. Subtract | $12 - 10 = 2$ percentage points | This is the plain distance between them |
| 3. Divide by the start | $\frac{2}{10} \times 100 = 20\%$ | This sizes the move against where the rate was |
| 4. Say it fully | "up 2 points, a 20% increase" | A bare "up 2%" would be wrong |

The same day, the government announced a further rise to 15%. From 12%, that is **3 points**, or $\frac{3}{12} = 25\%$. From the morning's 10%, it is **5 points**, or 50%. The 15% rate never took effect, and Britain left the arrangement that evening.

Central bank headlines often use a smaller unit, the **basis point**, which is one hundredth of a percentage point. So 100 basis points = 1 point, and the move from 10% to 12% was 200 basis points.

#### Worked example 2: why 50% down and 50% up do not cancel

Suppose (invented numbers) one unit of a currency is worth 20 US cents. It falls 50%, then rises 50%.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 290" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>A 50% fall then a 50% rise: 20 cents, 10 cents, 15 cents (svg_diagram)</title>  
<text x="320" y="22" text-anchor="middle" font-size="16" font-weight="bold" fill="currentColor">Same 50%, different base (svg_diagram)</text>  
<line x1="40" y1="60" x2="610" y2="60" stroke="currentColor" stroke-dasharray="6 5" />  
<text x="610" y="52" text-anchor="end" font-size="12" fill="currentColor">starting value</text>  
<rect x="60" y="60" width="100" height="180" fill="`#4a90d9`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="270" y="150" width="100" height="90" fill="`#d9774a`" fill-opacity="0.35" stroke="currentColor" />  
<rect x="480" y="105" width="100" height="135" fill="`#58a866`" fill-opacity="0.35" stroke="currentColor" />  
<line x1="40" y1="240" x2="610" y2="240" stroke="currentColor" />  
<text x="110" y="155" text-anchor="middle" font-size="18" fill="currentColor">20¢</text>  
<text x="320" y="200" text-anchor="middle" font-size="18" fill="currentColor">10¢</text>  
<text x="530" y="178" text-anchor="middle" font-size="18" fill="currentColor">15¢</text>  
<text x="215" y="112" text-anchor="middle" font-size="14" fill="currentColor">−10¢ →</text>  
<text x="215" y="132" text-anchor="middle" font-size="12" fill="currentColor">half of 20</text>  
<text x="425" y="120" text-anchor="middle" font-size="14" fill="currentColor">+5¢ →</text>  
<text x="425" y="140" text-anchor="middle" font-size="12" fill="currentColor">half of 10</text>  
<line x1="530" y1="62" x2="530" y2="103" stroke="currentColor" stroke-dasharray="3 3" />  
<text x="538" y="87" font-size="12" fill="currentColor">5¢ short</text>  
<text x="110" y="264" text-anchor="middle" font-size="13" fill="currentColor">Start</text>  
<text x="320" y="264" text-anchor="middle" font-size="13" fill="currentColor">After 50% fall</text>  
<text x="530" y="264" text-anchor="middle" font-size="13" fill="currentColor">After 50% rise</text>  
</svg>

1. **Fall:** $20 \times 0.5 = 10$ cents. The base is 20.
2. **Rise:** $10 \times 1.5 = 15$ cents. The base is now 10.
3. **Net:** $\frac{15 - 20}{20} \times 100 = -25\%$.

To get back to 20 from 10, the currency must rise by $\frac{10}{10} = 100\%$. In general, after a fall of fraction $f$, the required rise $r$ solves $(1-f)(1+r) = 1$, so:

$$
r = \frac{f}{1-f}
$$

| Fall | Rise needed to recover |
| --- | --- |
| 10% | about 11.1% |
| 20% | 25% |
| 50% | 100% |
| 75% | 300% |

#### Worked example 3: shares and "relative to"

A **share** is a part divided by the whole that contains it. If a country sells 200 billion dollars of goods abroad and 30 billion of that is steel, steel's share is $\frac{30}{200} = 15\%$.

Headlines also size one amount against another that does *not* contain it. The most common case is government debt (money the government has borrowed and not yet repaid) relative to **GDP**, gross domestic product, the total value of what a country produces in a year. The arithmetic is the same, but the result can exceed 100%.

Invented case: debt is 90 billion dollars in both years, while GDP drops from 100 billion to 90 billion.

1. Year 1: $\frac{90}{100} = 90\%$. Divide by GDP because it is the yardstick named after "relative to".
2. Year 2: $\frac{90}{90} = 100\%$. Use the new year's GDP.
3. Gap: $100 - 90 = 10$ percentage points.
4. Relative move: $\frac{10}{90} \times 100 \approx 11.1\%$.

The ratio climbed although **the debt did not change at all**. Always check both the top and the bottom.

### Faded Example

Invented headline: *"Debt leaps from 60% of GDP as economy shrinks."*

|  | Year 1 | Year 2 |
| --- | --- | --- |
| Government debt (billion dollars) | 120 | 135 |
| GDP (billion dollars) | 200 | 180 |

> [!question] Fill the blanks
>
> 1. Year 1 ratio: $\frac{120}{200} = 60\%$ (done for you)
> 2. Year 2 ratio: $\frac{135}{\_\_\_} = \_\_\_\%$
> 3. Change in the ratio: $\_\_\_$ percentage points
> 4. Percent change in the ratio: $\frac{\_\_\_}{\_\_\_} \times 100 = \_\_\_\%$
> 5. Percent change in debt: $\_\_\_\%$
> 6. Percent change in GDP: $\_\_\_\%$

> [!check]- Answer & Why  
> 2. $\frac{135}{180} = 75\%$. Each year's debt is sized against that year's GDP.  
> 3. $75 - 60 = +15$ points. Subtracting two percentages gives points.  
> 4. $\frac{15}{60} \times 100 = +25\%$. The starting *ratio* is the base.  
> 5. $\frac{135 - 120}{120} \times 100 = +12.5\%$.  
> 6. $\frac{180 - 200}{200} \times 100 = -10\%$.
>
> Adding 12.5 and 10 gives 22.5, not 25. The ratio is a division, so work it directly: $\frac{1.125}{0.90} = 1.25$.

### Boundary Conditions & Failure Modes

| Situation | What goes wrong | What to do |
| --- | --- | --- |
| Start is zero | Percent change is undefined, since you cannot divide by zero | State the change in units |
| Start is negative, or the sign flips | The formula's sign or size can mislead | Describe the move in words and amounts |
| Start is tiny | A rise from 1 to 3 is "200%" but only 2 units | Report the amounts as well |
| Several percent changes in a row | Adding them ignores the changing base | Multiply by each factor in turn |
| A share falls | The part may still have grown | Check the part and the whole separately |

For the last row: if sales to one country go from 20 of 100 to 24 of 160, the part **rose 20%** while its share **fell from 20% to 15%**.

**Size is not a verdict.** These tools tell you how big something is, not whether it is harmful. A *trade deficit* (buying more from abroad than you sell abroad) of 3% of GDP is not automatically a 3% loss. A government with debt at 100% of GDP is also not automatically in the position of a household owing a year's income. Judging either takes tools from later units.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem: an invented crisis  
> **A.** The central bank of Veloria raises its main rate from 8% to 14%, then later cuts it to 10.5%. For each move, and for the net change, give the percentage points and the percent change. Also give the first move in basis points.
>
> **B.** Veloria sells 80 billion dollars of goods abroad, 12 billion of it to one neighbour. The neighbour imposes a tariff (a tax on imports), and sales to it fall 25%. Other sales are unchanged. Find the neighbour's old and new share, the change in points, and the percent change in Veloria's total sales abroad.

> [!check]- Answer & Why  
> **A.**
>
| Move | Points | Percent change |
| --- | --- | --- |
| 8% to 14% | +6 (600 basis points) | $\frac{6}{8} = +75\%$ |
| 14% to 10.5% | −3.5 | $\frac{-3.5}{14} = -25\%$ |
| Net, 8% to 10.5% | +2.5 | $\frac{2.5}{8} = +31.25\%$ |
>
> Points can be added: $6 - 3.5 = 2.5$. Percent changes cannot: $75 - 25 = 50$, which is wrong because the two moves have different bases.
>
> **B.** The old share is $\frac{12}{80} = 15\%$. Sales to the neighbour become $12 \times 0.75 = 9$, and total sales become $80 - 3 = 77$. The new share is $\frac{9}{77} \approx 11.7\%$, a fall of about 3.3 points. Total sales changed by $\frac{-3}{80} = -3.75\%$. The 25% fall applies only to the part sold to the neighbour, and the whole shrinks too, so divide by 77 rather than 80.

> [!question] Transfer: a peg breaks  
> Argentina had fixed one peso at one US dollar. The peg was abandoned in early 2002, and by mid-2002 a dollar cost close to 4 pesos (use 4).
>
> 1. By what percent did the peso price of a dollar change?
> 2. By what percent did the dollar value of a peso change?
> 3. A headline says "Peso loses 300%". What is wrong?
> 4. What percent rise in its dollar value would the peso need to return to one dollar?

> [!check]- Answer & Why
>
> 1. The price of a dollar went from 1 peso to 4: $\frac{4-1}{1} = +300\%$.
> 2. The value of a peso went from $1.00 to $0.25: $\frac{0.25 - 1}{1} = -75\%$.
> 3. It takes the dollar's rise and calls it the peso's fall. Losing 100% would already mean the peso was worth nothing.
> 4. $\frac{1 - 0.25}{0.25} = +300\%$. The base is now the small value, 0.25.
>
> One event gives two different percentages because the two questions track different quantities. Always ask **"the price of what, measured in what?"**

### Retention Anchors

**Decision triggers**

- "Rose" or "fell" means find the start value and divide by it.
- Two percentages being compared means stating points, percent, or both, by name.
- "Share of" or "relative to" means finding the bottom number first.

**Invariants**

- Percent change = change ÷ **start** × 100.
- Percentage points = new percent − old percent.
- 1 percentage point = 100 basis points.
- After a fall of fraction $f$, recovery needs a rise of $\frac{f}{1-f}$.

**Error traps**

- "4% to 6% is up 2%." It is up 2 points, or 50%.
- "Down 50% then up 50% is even." It is down 25%.
- "The ratio rose, so the debt rose." The bottom may have shrunk.
- "The percentage is large, so the harm is large." Check the amounts, and judge harm separately.

**Next unit:** *What Money Buys*.

## What Money Buys: Indexes, Compounding, and Real Values

## What Money Buys: Indexes, Compounding, and Real Values

### Advance Organizer

In 1970 the United States federal minimum wage was $1.60 an hour. By 1980 it was $3.10, almost double. Those years are remembered for **stagflation**, meaning fast-rising prices together with a weak job market. Did an hour of minimum-wage work buy more at the end of the decade than at the start?

**Goal.** By the end you can build a price index, strip price change out of a money amount, and compound a growth rate year by year.

**Refreshers**

- A percent change is the change divided by the starting value, while percentage points measure the plain gap between two percentages.
- To rearrange an equation, do the same operation to both sides until the unknown stands alone.

**When to use this.** Use it whenever money amounts from different times are compared, such as pay, prices, budgets or export earnings. Later judgments about price shocks and currency crises rest on it.

> [!question] Entry Prediction
>
> 1. A worker's hourly pay rises from $1.60 to $3.10. Can the worker buy more? What else would you need to know?
> 2. A $100 grocery bill rises by 10\% a year for three years. Is the final bill $130?

> [!check]- Answer & Why
>
> 1. You cannot tell from pay alone. Pay says how many dollars arrive, not what each dollar buys. You need to know how much prices changed over the same period.
> 2. No. It is $133.10. The second and third increases apply to a bill that has already grown, so each one adds more than $10.

---

### Conceptual Why + Worked Example

A dollar is a measuring stick whose length can change. When prices generally rise, which is called **inflation**, each dollar buys less. Your **purchasing power** is the quantity of goods and services your money can buy.

#### Step 1: Measure a price against a starting point

A **price index** reports a price relative to its price in a chosen **base year**, which is set to 100.

$$
\text{Price index in a year} = \frac{\text{price in that year}}{\text{price in the base year}} \times 100
$$

Suppose we track one good, a loaf of bread, with Year 1 as the base.

| Year | Price of a loaf | Calculation | Price index |
| --- | --- | --- | --- |
| 1 | $2.00 | $2.00 / 2.00 \times 100$ | 100 |
| 2 | $2.50 | $2.50 / 2.00 \times 100$ | 125 |
| 3 | $3.00 | $3.00 / 2.00 \times 100$ | 150 |

An index of 150 means the price is 50% above the base year. From Year 2 to Year 3 the index rises 25 **points**, but the price rises $25/125 = 20\%$. Index points and percent changes match only when you start from 100.

#### Step 2: Remove the price change

The **nominal value** is the money amount as written at the time. The **real value** is that amount adjusted to what it would buy at base-year prices.

$$
\text{Real value} = \frac{\text{nominal value}}{\text{price index}} \times 100
$$

**Why divide?** An index of 150 says things cost 1.5 times as much as in the base year. Dividing by 1.5 undoes that increase.

Say weekly pay is $40 in Year 1 and $45 in Year 3.

| Year | Nominal pay | Index | Real pay (Year 1 dollars) | Check: loaves bought |
| --- | --- | --- | --- | --- |
| 1 | $40 | 100 | $40 | $40 / 2.00 = 20$ |
| 3 | $45 | 150 | $30 | $45 / 3.00 = 15$ |

Nominal pay rose 12.5%, yet real pay fell 25%. The loaf count confirms it, going from 20 to 15. **A bigger money amount does not guarantee more purchasing power.**

```mermaid
flowchart TD
    P0["Price of the good in the base year"] --> I["Price index = current price ÷ base price × 100"]
    P1["Price of the same good in a later year"] --> I
    N["Money amount in that later year (nominal)"] --> R["Real value = nominal ÷ index × 100"]
    I --> R
    R --> C["Compare with other amounts in base-year money"]
```

#### Back to the minimum wage

Official statisticians track many goods and services together. The US **Consumer Price Index (CPI)** combines them into one index, and the arithmetic for removing price change is the same. Its base is the 1982–84 average, set to 100.

| Year | Nominal minimum wage | CPI (annual average) | Real wage (1982–84 dollars) |
| --- | --- | --- | --- |
| 1970 | $1.60 | 38.8 | $1.60 / 38.8 \times 100 \approx 4.12$ |
| 1980 | $3.10 | 82.4 | $3.10 / 82.4 \times 100 \approx 3.76$ |

The wage rose about 94%, but the index rose about 112%. The real wage therefore **fell about 9%**. The worker received more dollars and could buy less.

#### Step 3: Compound a growth rate

**Compound growth** means each period's percentage applies to the amount at the end of the previous period, including earlier increases.

A rise of 10% turns an amount into 110% of what it was, so multiply by **1.10**. This multiplier is the **growth factor**. Here is the grocery bill:

| Year | Starting bill | Increase (10% of the start) | Ending bill |
| --- | --- | --- | --- |
| 1 | $100.00 | $10.00 | $110.00 |
| 2 | $110.00 | $11.00 | $121.00 |
| 3 | $121.00 | $12.10 | $133.10 |

**Three years of 10% growth add 33.1%, not 30%.** When the rate stays the same, you can write the repeated multiplication with an exponent:

$$
\text{Final} = \text{Start} \times (1 + r)^n
$$

Here $r$ is the growth rate as a decimal and $n$ is the number of years. So $100 \times 1.10^3 = 133.10$.

#### Putting all three together

Pay starts at $1,000 and grows 5% a year. The price of the good we track grows 10% a year. What happens to real pay after two years?

1. **Compound pay,** because each raise builds on the last: $1000 \times 1.05^2 = 1102.50$.
2. **Compound the index,** because price rises also build on each other: $100 \times 1.10^2 = 121$.
3. **Remove the price change:** $1102.50 / 121 \times 100 \approx 911.16$.
4. **Compare in the same base-year money:** $(911.16 - 1000)/1000 \approx -8.9\%$.

Pay rose every year, and purchasing power still fell.

---

### Faded Example

A bowl of noodles costs $4.00 in Year 1 (the base), $4.40 in Year 2 and $4.84 in Year 3. Monthly pay is $800 in Year 1 and grows 8% a year.

> [!question] Fill in the missing steps
>
> 1. Index: Year 1 = 100, Year 2 = ____, Year 3 = ____
> 2. Year 3 nominal pay: $800 \times$ ____ $\times$ ____ $=$ ____
> 3. Year 3 real pay: ____ $/$ ____ $\times 100 =$ ____
> 4. Percent change in real pay from Year 1: ____
> 5. Check your answer by counting bowls in Year 1 and Year 3.

> [!check]- Answer & Why
>
> 1. Year 2 = **110** and Year 3 = **121**. Each price is divided by the base price of $4.00, not by the previous year's price.
> 2. $800 \times 1.08 \times 1.08 = \mathbf{933.12}$. The second raise applies to the already raised pay.
> 3. $933.12 / 121 \times 100 \approx \mathbf{771.17}$. Dividing removes the 21% price rise.
> 4. About **−3.6%**. Pay grew more slowly than the noodle price.
> 5. Year 1 buys $800/4.00 = 200$ bowls. Year 3 buys $933.12/4.84 \approx 192.8$ bowls, also a fall of about 3.6%.

---

### Boundary Conditions & Failure Modes

**Subtracting percentages is only a shortcut.** "Pay growth minus price growth" roughly works when both changes are small. For the minimum wage it gives $94 - 112 = -18$, about double the true fall of 9%. For large changes, divide the growth factors:

$$
\text{Real change} = \frac{\text{pay growth factor}}{\text{price growth factor}} - 1
$$

**Changing rates need separate factors.** A 5% rise followed by a 20% rise is $1.05 \times 1.20 = 1.26$, a 26% rise. The single-exponent formula assumes one constant rate.

**Falls do not cancel equal rises.** A 50% rise followed by a 50% fall gives $1.50 \times 0.50 = 0.75$, leaving you 25% below the start.

**Use one base year throughout.** Changing the base changes the real dollar figures, but not the percent change between two years. With 1970 as the base, the 1980 index is about 212.4 and the real wage is about $1.46. Compared with $1.60, that is still a fall of about 9%.

**An index only covers what it measures.** A bread index tells you about bread. Even the CPI may not match one household's spending, and changes in product quality make comparisons harder.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> A bus ride costs $1.50 in Year 1 (the base). The fare rises 20\% in Year 2, then 25\% in Year 3. A monthly salary goes from $2,000 in Year 1 to $2,950 in Year 3.
>
> 1. What is the Year 3 fare index?
> 2. Measured in bus rides, did real salary rise or fall, and by what percent?
> 3. What Year 3 salary would have kept real salary unchanged?

> [!check]- Answer & Why
>
> 1. $100 \times 1.20 \times 1.25 = \mathbf{150}$. The 25% applies to the already higher fare.
> 2. Real salary is $2950/150 \times 100 \approx 1966.67$, a **fall of about 1.7%**. Adding 20% and 25% would give an index of 145 and a false *gain* of about 1.7%. Here the adding error reverses the conclusion.
> 3. Set $S / 150 \times 100 = 2000$. Rearranging gives $S = \mathbf{3000}$.

> [!question] Transfer: a currency crisis (hypothetical)  
> A country's money is rapidly losing value. Prices rise 50% a year for three years. The government announces that it has **tripled** public employees' pay over the same period and calls this a large gain for them. Evaluate the claim.

> [!check]- Answer & Why  
> The claim is false for purchasing power. Prices are multiplied by $1.50^3 = 3.375$, while pay is multiplied by 3. Real pay changes by $3/3.375 - 1 \approx \mathbf{-11\%}$.
>
> The tempting error is to add $50 + 50 + 50 = 150\%$, so prices would be only 2.5 times higher and workers would seem to gain. Compounding shows prices are 237.5% higher, while tripled pay is only 200% higher.

---

### Retention Anchors

**Decision triggers**

- When you see money amounts from different years, ask what happened to prices.
- When you see a yearly rate over several years, multiply growth factors.
- When you see "record pay," "record spending" or "record exports," ask whether the figure is nominal or real.

**Invariants**

- The base year's index is 100.
- Real value = nominal value ÷ price index × 100.
- Real value rises only if the money amount grows proportionally more than the price index.

**Error traps**

- "More dollars means I can buy more." Check the index first.
- "Three years at 10% is 30%." It is 33.1%.
- "The index rose 25 points, so prices rose 25%." That holds only when the starting index is 100.
- Comparing real values that use different base years.

## Reading a Graph Without Fooling Yourself

## Reading a Graph Without Fooling Yourself

### Advance Organizer

**Where you are:** Chapter 0 builds the tools for reading an economy. This unit moves from single headline numbers to **pictures of numbers over time**.

**Refresher (ch00.it01):** A percent change is $(\text{new} - \text{old}) \div \text{old}$, while a percentage-point change is one percentage minus another.

**Problem solved:** A headline says "inflation is falling." Many readers hear "prices are falling." A chart can show why that is wrong, but only if you read what its axes measure.

| Tool | Question it answers |
| --- | --- |
| Axes and slope | What is measured, and how fast is it moving? |
| Level versus rate of change | Is the *thing* falling, or only its *speed*? |
| Other-things-equal reasoning | What must stay fixed before I say "A caused B"? |

A **time series** is one quantity recorded at successive dates, usually drawn with time running left to right.

> [!question] Entry Prediction  
> **Inflation** is the percent change in a price index over a period. In the United States, it was about 8.0% in 2022 and 4.1% in 2023, so a chart of inflation slopes **downward** between those years.
>
> What happened to the general level of prices in 2023?  
> (a) It fell. (b) It stayed the same. (c) It kept rising.
>
> Commit to one answer and give a reason.

> [!check]- Answer & Why  
> **(c) It kept rising.** An inflation rate of 4.1% means prices were about 4.1% higher than the year before. The falling line says the *rise got smaller*. Prices would have fallen only if inflation had been below 0%.

### Concrete-to-Abstract Model

#### Grounded case: a currency peg breaks

A **central bank** is the public institution that manages a country's money. An **exchange rate** is the price of one country's money in another's. A **peg** is a central bank's promise to hold that rate at, or very near, a chosen value.

Thailand held its currency, the baht, at about 25 per US dollar. On 2 July 1997 it gave up the peg.

| Month | Baht per US dollar (rounded, approximate) |
| --- | --- |
| June 1997 | 25 |
| September 1997 | 36 |
| December 1997 | 45 |
| January 1998 | 54 |
| March 1998 | 41 |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" style="max-width:100%;height:auto;font-family:sans-serif" fill="currentColor">  
<title>Thai baht per US dollar, June 1997 to March 1998 (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="15">Baht needed to buy 1 US dollar (svg_diagram)</text>  
<g stroke="currentColor" opacity="0.2"><line x1="70" y1="200" x2="600" y2="200" /><line x1="70" y1="120" x2="600" y2="120" /><line x1="70" y1="40" x2="600" y2="40" /></g>  
<line x1="70" y1="40" x2="70" y2="280" stroke="currentColor" />  
<line x1="70" y1="280" x2="600" y2="280" stroke="currentColor" />  
<g font-size="12" text-anchor="end"><text x="62" y="284">0</text><text x="62" y="204">20</text><text x="62" y="124">40</text><text x="62" y="44">60</text></g>  
<g font-size="12" text-anchor="middle"><text x="70" y="298">Jun 97</text><text x="247" y="298">Sep 97</text><text x="423" y="298">Dec 97</text><text x="482" y="298">Jan 98</text><text x="600" y="298">Mar 98</text></g>  
<polyline points="70,180 247,136 423,100 482,64 600,116" fill="none" stroke="currentColor" stroke-width="3" />  
<g><circle cx="70" cy="180" r="4" /><circle cx="247" cy="136" r="4" /><circle cx="423" cy="100" r="4" /><circle cx="482" cy="64" r="4" /><circle cx="600" cy="116" r="4" /></g>  
<g font-size="13" text-anchor="middle"><text x="86" y="170">25</text><text x="247" y="124">36</text><text x="418" y="88">45</text><text x="482" y="52">54</text><text x="600" y="104">41</text></g>  
<text x="335" y="328" text-anchor="middle" font-size="12">Horizontal spacing matches months elapsed. Higher = weaker baht.</text>  
</svg>

**Read the axes before the line.**

- The **horizontal axis** is time. Equal distances should mean equal lengths of time.
- The **vertical axis** is the measured quantity, with its **unit**: here, baht per dollar.
- Direction depends on the unit. This line going **up** means the baht is getting **weaker**, because each dollar costs more baht.
- Check where the vertical axis **starts**. An axis that begins well above zero can make a small change look dramatic.

**Slope** is how steep the line is:

$$
\text{slope} = \frac{\text{change in vertical value}}{\text{change in time}}
$$

| Segment | Calculation | Slope (baht per dollar, per month) | Meaning |
| --- | --- | --- | --- |
| Jun to Sep | $(36-25) \div 3$ | about $+3.7$ | weakening |
| Sep to Dec | $(45-36) \div 3$ | $+3.0$ | weakening, more slowly |
| Dec to Jan | $(54-45) \div 1$ | $+9.0$ | weakening fastest |
| Jan to Mar | $(41-54) \div 2$ | $-6.5$ | partly recovering |

The line falls after January, yet 41 is still far above 25. A falling line does not mean "back to where we started."

#### Same episode, two pictures: level and rate

A **level** is how high something is at a date. A **rate of change** is how fast the level is moving, here in percent per year.

The chart below uses the US Consumer Price Index for all urban consumers (annual averages from the Bureau of Labor Statistics), rebased so that 2020 = 100.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 460" role="img" style="max-width:100%;height:auto;font-family:sans-serif" fill="currentColor">  
<title>US price level and inflation rate, 2020 to 2024 (svg_diagram)</title>  
<text x="320" y="18" text-anchor="middle" font-size="14">LEVEL: price index, 2020 = 100 (axis starts at 90) (svg_diagram)</text>  
<line x1="60" y1="40" x2="60" y2="200" stroke="currentColor" />  
<line x1="60" y1="200" x2="610" y2="200" stroke="currentColor" />  
<g font-size="12" text-anchor="end"><text x="52" y="204">90</text><text x="52" y="164">100</text><text x="52" y="124">110</text><text x="52" y="84">120</text><text x="52" y="44">130</text></g>  
<polyline points="90,160 215,141 340,108 465,89 590,75" fill="none" stroke="currentColor" stroke-width="3" />  
<g font-size="12" text-anchor="middle"><text x="96" y="150">100.00</text><text x="215" y="129">104.70</text><text x="340" y="96">113.08</text><text x="465" y="77">117.73</text><text x="590" y="63">121.20</text><text x="90" y="216">2020</text><text x="215" y="216">2021</text><text x="340" y="216">2022</text><text x="465" y="216">2023</text><text x="590" y="216">2024</text></g>  
<text x="320" y="248" text-anchor="middle" font-size="14">RATE: inflation, % change from previous year</text>  
<line x1="60" y1="270" x2="60" y2="430" stroke="currentColor" />  
<line x1="60" y1="430" x2="610" y2="430" stroke="currentColor" />  
<g font-size="12" text-anchor="end"><text x="52" y="434">0%</text><text x="52" y="354">5%</text><text x="52" y="274">10%</text></g>  
<polyline points="215,355 340,302 465,364 590,384" fill="none" stroke="currentColor" stroke-width="3" />  
<g font-size="12" text-anchor="middle"><text x="215" y="343">4.7%</text><text x="340" y="290">8.0%</text><text x="465" y="352">4.1%</text><text x="590" y="372">2.9%</text><text x="90" y="448">2020</text><text x="215" y="448">2021</text><text x="340" y="448">2022</text><text x="465" y="448">2023</text><text x="590" y="448">2024</text></g>  
<g stroke="currentColor" stroke-dasharray="4 4" opacity="0.4"><line x1="340" y1="112" x2="340" y2="200" /><line x1="465" y1="93" x2="465" y2="200" /><line x1="340" y1="306" x2="340" y2="430" /><line x1="465" y1="368" x2="465" y2="430" /></g>  
</svg>

Between the dashed lines, the **top line rises** while the **bottom line falls**. Both are correct.

**Invariant:**

| Inflation rate is... | The price level is... |
| --- | --- |
| Positive and getting larger | rising by a bigger percentage each period |
| Positive and getting smaller (**disinflation**) | still rising, by a smaller percentage |
| Zero | flat |
| Negative (**deflation**) | falling |

The **sign** of the rate (above or below zero) tells you the direction of the level. The **slope** of the rate line tells you only whether the change is speeding up or slowing down.

#### Holding other things equal

Two lines can move together for several reasons. **Other-things-equal reasoning** (in Latin, *ceteris paribus*) asks: *if only A had changed, and everything else relevant had stayed the same, what would B have done?*

```mermaid
flowchart TD
    O["Observed: A and B move together"]
    O --> E1["A causes B"]
    O --> E2["B causes A: arrow runs backwards"]
    O --> E3["A third factor C moves both"]
    O --> E4["No link: both just trend over time"]
    E1 --> T["Name what must be held fixed"]
    E2 --> T
    E3 --> T
    E4 --> T
    T --> Q{"Is there a comparison that differs mainly in A?"}
    Q -->|Yes| S["Stronger causal claim, with stated assumptions"]
    Q -->|No| W["Say 'moved together', not 'caused'"]
```

### Worked -> Faded Practice + Misconception Repair

#### Worked Example 1: from level to rate to sketch

| Year | Price index | Change in index points | Inflation |
| --- | --- | --- | --- |
| 2020 | 100.00 | n/a | n/a |
| 2021 | 104.70 | $+4.70$ | 4.7% |
| 2022 | 113.08 | $+8.38$ | 8.0% |
| 2023 | 117.73 | $+4.65$ | 4.1% |
| 2024 | 121.20 | ? | ? |

**Step 1: Name the axes.** Time goes across and the index goes up. *Why:* without units, a slope has no meaning.

**Step 2: Find the slope of the level.** From 2022 to 2023 it is $117.73 - 113.08 = 4.65$ index points per year. *Why:* this is how far the line climbs in one year.

**Step 3: Turn the slope into a percent rate.**

$$
\frac{4.65}{113.08} \approx 4.1\%
$$

*Why:* inflation compares the climb with where the level **started** that year.

**Step 4: Say it in two parts.** "In 2023 the price level **rose**, and it rose **more slowly** than in 2022." *Why:* one part reports the level's direction, the other the rate's.

**To sketch any time series:** label both axes with units, choose even time spacing, mark the vertical starting value, plot the points, then join them.

> [!question] Faded Step  
> Complete the 2024 row. Then state what happened to the level and to the rate.

> [!check]- Answer & Why  
> Change in points: $121.20 - 117.73 = 3.47$. Inflation: $3.47 \div 117.73 \approx 2.9\%$.
>
> The **level rose** because the rate is above zero. The **rate fell** from 4.1% to 2.9%, so the rise was proportionally smaller. Dividing by 100 instead of 117.73 would give 3.47%, which measures the change against 2020 rather than against the year before.

#### Misconception repair 1: "The inflation line fell, so prices fell"

The 2023 row refutes this: inflation fell from 8.0% to 4.1%, while the index **rose** from 113.08 to 117.73. Lower inflation does not undo earlier price rises. To undo them, the rate would have to go **negative**.

A related trap: a level growing at a **constant** percent rate gets steeper over time, because of compound growth. A flat rate line therefore does not mean a flat level.

#### Worked Example 2: did the tariff do it?

A **tariff** is a tax on imported goods. These numbers are invented: a country puts a tariff on washing machines, and over the next year their price index goes from 100 to 112.

1. **Resist the first answer.** "The tariff raised prices 12%" assumes nothing else changed. *Why:* materials, shipping or the exchange rate may also have moved.
2. **Find a comparison.** Refrigerators use similar materials and import routes but got no new tariff. Their index went from 100 to 104.
3. **State the assumption.** Without the tariff, washer prices would have risen about as much as refrigerator prices.
4. **Estimate.** $12\% - 4\% = 8$ percentage points is the part attributed to the tariff, **if** the assumption holds.

The comparison must be untouched by the suspected cause. Clothes dryers would be a poor choice, because they are often bought in matching pairs with washers. Research on the 2018 US washer tariffs found that dryer prices rose too.

#### Faded Practice: separate two causes

Invented numbers: a litre of imported fuel costs 1.00 US dollar, and 1 dollar costs 20 pesos. A year later the fuel costs 1.10 dollars, and 1 dollar costs 24 pesos. Sellers pass on the full cost, with no taxes or subsidies (government payments that lower a price).

- **Before:** $1.00 \times 20 = 20$ pesos
- **After:** $1.10 \times 24 = 26.40$ pesos, a rise of 32%
- **Hold the exchange rate fixed at 20:** $1.10 \times 20 = 22$ pesos, a rise of 10%

> [!question] Faded Step  
> Hold the dollar price of fuel fixed instead. How large is the rise from the exchange rate alone? Why do the two separate effects not add to 32%?

> [!check]- Answer & Why  
> $1.00 \times 24 = 24$ pesos, a rise of **20%**.
>
> The separate effects add to 30%, not 32%, because the changes compound: $1.10 \times 1.20 = 1.32$. The extra 2 percentage points arise because the higher dollar price is also converted at the weaker exchange rate. Holding one thing fixed shows what each change does **by itself**.

#### Misconception repair 2: "The lines move together, so one causes the other"

A country's price index and a child's height may both rise every year for ten years. Neither causes the other: both simply increase with time. Matching lines are a **reason to investigate**, not a finished explanation. The baht chart, likewise, shows *when* and *how far* the rate moved, but does not by itself show *why*.

### Exit Check (Production & Transfer)

> [!question] Causal Explanation  
> A friend says, "Inflation dropped from 8% to 4%, so my groceries should be cheaper than last year." Explain what is wrong, using the words **level** and **rate**. Also say what inflation can and cannot tell you about groceries alone.

> [!check]- Answer & Why  
> The 4% is a **rate**: the general price **level** is still about 4% higher than a year earlier. A drop from 8% to 4% means the level is climbing more slowly, not coming down.
>
> A general price index also averages many items. Groceries could rise faster or slower than the average, or even fall. To judge groceries you need a grocery price index.

> [!question] Transfer: an invented inflation shock  
> The country of Vetria imposes a broad import tariff at the start of 2031.
>
| Year | Price index |
| --- | --- |
| 2030 | 200.0 |
| 2031 | 240.0 |
| 2032 | 264.0 |
| 2033 | 277.2 |
>
> A minister says, "Inflation has fallen every year since 2031. So prices are coming down, and our tariff is what is bringing them down."
>
> 1. Calculate inflation for 2031 to 2033.
> 2. Describe a sketch of the level line and of the rate line.
> 3. Judge both claims, and say what you would need to hold fixed or compare.

> [!check]- Answer & Why  
> **1. Rates:** $40 \div 200 = 20\%$, then $24 \div 240 = 10\%$, then $13.2 \div 264 = 5\%$.
>
> **2. Sketch:** The level line **rises** throughout, with smaller climbs each year (40, 24, 13.2 points). The rate line **falls** from 20% to 10% to 5% and stays above zero.
>
> **3a. "Prices are coming down":** False. All three rates are positive, so the level rose every year.
>
> **3b. "The tariff is bringing them down":** Not supported. Inflation was lower in 2032 than in 2031, but timing alone does not show why. A one-time tariff might raise the level once and then stop adding to inflation, so the rate could fall **as the initial jump passes**. Changes in the exchange rate, import costs or central bank actions could also matter.
>
> You would want Vetria's inflation **before** 2031, and a comparison with a similar economy, or similar goods, not affected by the tariff but facing the same outside conditions.

### Retention Anchors

**Core primitives**

- **Axes:** what is measured, in what unit, over what time, starting where.
- **Slope:** change in the vertical value per unit of time.
- **Level:** how high. **Rate of change:** how fast it is moving.
- **Other things equal:** what would happen if only the suspected cause changed.

**Causal edges and reasoning links**

- Positive inflation → price level rises.
- Falling but positive inflation → price level rises by a smaller percentage.
- Moving together → investigate direction, third factors and shared trends before claiming cause.

**Boundary conditions**

- "Up" is good or bad only once you know the unit.
- A comparison helps only if the suspected cause leaves it untouched.
- An other-things-equal estimate is only as good as its stated assumptions.

**Next Steps:** In **ch00.it04, How a Price Forms**, you will use two lines on one graph to study how a price is set, with "other things equal" deciding what each line holds fixed.

## How a Price Forms: Supply and Demand

## How a Price Forms: Supply and Demand

### Advance Organizer

A central-bank decision (from the public institution that manages a country's money), an inflation shock (a general jump in prices), a currency crisis and a tariff dispute (a fight over a tax on imports) look very different. Each one, though, involves **some price being pushed**: the price of borrowing, of goods, of a currency or of an import.

This unit gives you the first tool for those cases, a way to say *why* a price moved and what happened to the amount bought and sold.

**Refresher (Reading a Graph):** read both axis titles and units before you read any line or slope. From everyday buying, you already know that a higher price usually makes you buy less.

> [!question] Entry Prediction  
> A typhoon destroys much of an onion harvest. The market price rises, and fewer kilos are sold. Which description is best? Commit before reading on.
>
> - **A.** Demand fell, because people are buying less.
> - **B.** Supply fell. Buyers bought less because the price rose, but their demand did not change.
> - **C.** Demand and supply both fell.

> [!check]- Answer & Why  
> **B.** The typhoon changed what growers can offer. It did not change how much buyers would want at any particular price. "People bought less" and "demand fell" mean different things in economics, and separating them is the main job of this unit.

### Intuition to Formalism (Concreteness Fading)

#### A real episode

In December 2022, red onions in some Metro Manila markets sold for around ₱700 per kilogram. People debated the causes, including a short harvest, the timing of imports and hoarding by traders. To judge explanations like these, you need a model of how any price forms.

#### A small market you can see

Picture one town's weekend onion market with many buyers and many sellers. *The numbers below are invented to make the logic clear. They are not data from 2022.*

| Price (₱/kg) | Kilos buyers would buy | Kilos sellers would offer | What happens |
| --- | --- | --- | --- |
| 40 | 1,000 | 200 | 800 short |
| 60 | 800 | 400 | 400 short |
| **80** | **600** | **600** | **Plans match** |
| 100 | 400 | 800 | 400 unsold |
| 120 | 200 | 1,000 | 800 unsold |

- At ₱60, buyers want more than sellers offer. This is a **shortage**. Some buyers go home empty-handed, so they offer more, and sellers see they can ask more. The price is pushed **up**.
- At ₱100, sellers offer more than buyers want. This is a **surplus**. Sellers with unsold onions cut their price to avoid taking them home to rot. The price is pushed **down**.
- At ₱80, neither pressure exists.

#### The picture

Economists put **price on the vertical axis** and **quantity on the horizontal axis**. This is a convention, so learn it as it is.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 360" width="520" style="max-width:100%;height:auto" role="img" aria-label="Demand and supply cross at 80 pesos and 600 kilos (svg_diagram)">  
<title>Onion market: demand and supply (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<line x1="70" y1="20" x2="70" y2="310" />  
<line x1="70" y1="310" x2="500" y2="310" />  
</g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.5">  
<line x1="70" y1="150" x2="280" y2="150" />  
<line x1="280" y1="150" x2="280" y2="310" />  
</g>  
<line x1="140" y1="70" x2="420" y2="230" stroke="`#2f7ed8`" stroke-width="3" />  
<line x1="140" y1="230" x2="420" y2="70" stroke="`#e8710a`" stroke-width="3" />  
<line x1="210" y1="190" x2="350" y2="190" stroke="currentColor" stroke-width="2" />  
<line x1="210" y1="110" x2="350" y2="110" stroke="currentColor" stroke-width="2" />  
<circle cx="280" cy="150" r="5" fill="currentColor" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="10" y="16">Price (₱/kg)</text>  
<text x="360" y="350">Quantity (kg per weekend)</text>  
<text x="40" y="74">120</text>  
<text x="40" y="114">100</text>  
<text x="46" y="154">80</text>  
<text x="46" y="194">60</text>  
<text x="46" y="234">40</text>  
<text x="130" y="328">200</text>  
<text x="200" y="328">400</text>  
<text x="270" y="328">600</text>  
<text x="340" y="328">800</text>  
<text x="408" y="328">1,000</text>  
<text x="428" y="70">Supply</text>  
<text x="428" y="238">Demand</text>  
<text x="240" y="102">surplus 400</text>  
<text x="238" y="206">shortage 400</text>  
<text x="292" y="154">clearing point</text>  
</g>  
</svg>

#### The abstract rule

- **Demand** is the whole relationship between a good's price and the quantity buyers are willing and able to buy, holding other things equal. It is the entire line. The **quantity demanded** is one amount at one price.
- **Supply** is the whole relationship between price and the quantity sellers are willing to offer, holding other things equal. The **quantity supplied** is one amount at one price.
- The **market-clearing price** $P^*$ is the price at which the two quantities are equal:

$$
Q_d(P^*) = Q_s(P^*)
$$

### First-Principles Mechanism & Misconceptions

#### Why the lines slope

**Demand usually slopes down.** As onions get dearer, some households use fewer, some switch to something else and some can no longer afford as many.

**Supply usually slopes up.** A higher price makes it worth bringing onions from farther away, paying for extra labor or releasing onions held in storage.

#### Shift versus movement along a curve

This is the distinction that everything else rests on.

- A **movement along a curve** happens when the good's **own price** changes. The line stays where it is, and you read a different point on it.
- A **shift of a curve** happens when **something else** changes, so that the quantity is different **at every price**. "Right" means more at every price, and "left" means less.

| Can shift demand | Can shift supply |
| --- | --- |
| Buyers' incomes | Costs of seed, fertilizer, fuel, labor |
| Price of a replacement or partner good | Weather and technology |
| Tastes | Number of sellers |
| Number of buyers | Taxes on sellers, or government payments to them |
| Buyers' expectations of future prices | Sellers' expectations of future prices |

#### Worked example: the typhoon

**Step 1. Name the market and its price.** Town red onions, in pesos per kilo.

**Step 2. Ask which side the event touches first.** A typhoon destroys crops, so it touches sellers. Buyers' incomes and tastes are unchanged.

**Step 3. Find the direction.** Sellers can offer 400 kg less at every price, so supply shifts **left**.

**Step 4. Check the old price.** At ₱80, buyers still want 600 kg, but sellers now offer only 200 kg. The shortage of 400 kg pushes the price up.

**Step 5. Find where plans match again.**

| Price | Quantity demanded | Old quantity supplied | New quantity supplied |
| --- | --- | --- | --- |
| 80 | 600 | 600 | 200 |
| **100** | **400** | 800 | **400** |

The price rises from ₱80 to ₱100, which is 25% more. Sales fall from 600 kg to 400 kg, which is about 33% less.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 360" width="520" style="max-width:100%;height:auto" role="img" aria-label="Supply shifts left and buyers move along an unchanged demand curve (svg_diagram)">  
<title>Typhoon: supply shifts left (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none">  
<line x1="70" y1="20" x2="70" y2="310" />  
<line x1="70" y1="310" x2="500" y2="310" />  
</g>  
<g stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.5">  
<line x1="70" y1="150" x2="280" y2="150" />  
<line x1="280" y1="150" x2="280" y2="310" />  
<line x1="70" y1="110" x2="210" y2="110" />  
<line x1="210" y1="110" x2="210" y2="310" />  
</g>  
<line x1="140" y1="70" x2="420" y2="230" stroke="`#2f7ed8`" stroke-width="3" />  
<line x1="140" y1="230" x2="420" y2="70" stroke="`#e8710a`" stroke-width="3" opacity="0.45" />  
<line x1="70" y1="190" x2="280" y2="70" stroke="`#e8710a`" stroke-width="3" />  
<line x1="395" y1="80" x2="284" y2="80" stroke="currentColor" stroke-width="2" />  
<polygon points="276,80 286,75 286,85" fill="currentColor" />  
<circle cx="280" cy="150" r="5" fill="currentColor" opacity="0.5" />  
<circle cx="210" cy="110" r="5" fill="currentColor" />  
<g fill="currentColor" font-size="12" font-family="sans-serif">  
<text x="10" y="16">Price (₱/kg)</text>  
<text x="360" y="350">Quantity (kg per weekend)</text>  
<text x="40" y="114">100</text>  
<text x="46" y="154">80</text>  
<text x="200" y="328">400</text>  
<text x="270" y="328">600</text>  
<text x="428" y="70">Old supply</text>  
<text x="258" y="60">New supply</text>  
<text x="428" y="238">Demand</text>  
<text x="290" y="96">shift left</text>  
<text x="222" y="108">new point</text>  
<text x="290" y="154">old point</text>  
</g>  
</svg>

The causal chain is:

```mermaid
flowchart TD
    A["Typhoon destroys crops"] --> B["Supply shifts left"]
    B --> C["Shortage at the old price of 80"]
    C --> D["Price is bid upward"]
    D --> E["Buyers move along demand and buy less"]
    D --> F["Sellers move along NEW supply and offer more"]
    E --> G["Plans match at price 100 and 400 kg"]
    F --> G
```

#### Faded example: your turn

> [!question] The egg market  
> Eggs clear at ₱12 each, with 260 sold per day. A popular new breakfast dish makes buyers want 100 more eggs **at every price**. Some values are given below.
>
| Price | Old quantity demanded | New quantity demanded | Quantity supplied |
| --- | --- | --- | --- |
| 12 | 260 | ? | 260 |
| 14 | 220 | ? | 320 |
>
> Which curve shifts, and which way? What is the problem at ₱12? What are the new price and quantity? Which curve is moved *along*?

> [!check]- Answer & Why
>
> - **Demand shifts right**, because the new dish changes how much buyers want at each price.
> - At ₱12, quantity demanded is 360 and quantity supplied is 260, a **shortage of 100**.
> - At ₱14, quantity demanded is 320 and quantity supplied is 320, so the new point is **₱14 and 320 eggs**.
> - Sellers **move along supply**. They offer more because the price rose, and nothing about their costs changed.
>
> Sales rose by 60, not by the full 100, because the higher price made buyers trim some of their extra purchases.

#### Misconception 1: "A change in the good's own price shifts its demand curve"

> [!question] Predict  
> After the typhoon, onions cost ₱100 and buyers take only 400 kg. If a cheap truckload arrived and returned the price to ₱80, how much would buyers take?

> [!check]- Refute and Repair  
> **600 kg**, exactly as before. The demand line never moved. At ₱100 it always said 400 kg, and at ₱80 it always said 600 kg.
>
> **Why the wrong idea breaks:** suppose a higher price shifted demand left. Lower demand would cut the price, the lower price would shift demand again, and you could never say where the process ends.
>
> **Repair:** the own price is already on the axis, so a change in it moves you **along** the line. Only something *not* on the axes can shift the line.

#### Misconception 2: "Sellers alone set prices from their costs"

> [!question] Predict  
> Every seller paid ₱70 per kilo, wants a 30% markup and so posts ₱91. Demand and supply are as in the first table, where buyers take $1400 - 10P$ kilos and sellers offer $10P - 200$ kilos. What happens?

> [!check]- Refute and Repair  
> At ₱91, buyers take $1400 - 910 = 490$ kg while sellers offer $910 - 200 = 710$ kg. That leaves **220 kg unsold**. Sellers can post any price they like, but they cannot make buyers pay it. With onions spoiling, some cut their price, and the market is pushed toward ₱80.
>
> **Repair:** costs matter a great deal, but they act **through supply**. Higher costs shift supply left. Price comes from supply *and* demand together. A seller can even be forced to sell below cost when demand is weak.

#### Where the simple model stops

- It assumes many buyers and many sellers, none big enough to move the price alone. A single dominant seller has far more power over price, although buyers can still refuse to buy.
- It compares resting points and does not say how fast the price gets there. Some prices change hourly, and others stay fixed for months.
- It assumes the units are alike. Fresh and half-spoiled onions are really different goods.

### Contrasting Cases

|  | Oil, 1973–74 | Face masks, early 2020 | Rice ceiling, Philippines, 2023 |
| --- | --- | --- | --- |
| What happened | Arab producers cut output and restricted exports | A pandemic made far more people want masks | The government set a legal maximum price |
| Curve shifted | Supply, left | Demand, right | **Neither, because of the ceiling itself** |
| Price | Up | Up | Held down by law |
| Quantity | Pressure downward | Up as producers responded | Model predicts less offered than wanted |
| Type | Shift example | Shift example | **Non-example of a shift** |

**Oil.** The posted price went from about $3 to nearly $12 a barrel. Many users could not quickly change cars, heating or machinery, so their demand line was **steep**: price had to rise a lot to reduce purchases. Because oil is a cost in producing many other goods, this episode matters later for *stagflation*, which means rising prices together with a weak economy.

**Masks.** Price and quantity rose **together**. This does not show a demand line sloping upward. Demand moved right, and sellers travelled up their supply line.

**Rice.** In September 2023 the ceilings were ₱41 per kilo for regular milled rice and ₱45 for well-milled, and they lasted about a month. A ceiling below the clearing price does not create more rice. In our onion market, a ₱60 ceiling would mean buyers want 800 kg while sellers offer 400 kg. The real-world result also depends on enforcement, imports and government support.

#### Reading any single shift

| Shift | Price | Quantity |
| --- | --- | --- |
| Demand right | Up | Up |
| Demand left | Down | Down |
| Supply right | Down | Up |
| Supply left | Up | Down |

This table applies when demand slopes down, supply slopes up and only one curve shifts. If supply shifts left **and** demand shifts right, price rises for sure, but quantity could go either way, depending on which shift is larger.

### Exit Check (Unassisted Production)

Cover everything above before answering.

> [!question] 1. Mechanism recall  
> Draw a demand and supply diagram from memory, with both axes labeled. Pick a price **above** the crossing and explain, step by step, why it tends not to last.

> [!check]- Answer & Why  
> Price goes on the vertical axis and quantity on the horizontal. Demand slopes down, supply slopes up, and they cross at the clearing price and quantity.
>
> Above the crossing, sellers offer more than buyers want. The surplus leaves some sellers unable to sell, so they cut prices. As the price falls, buyers move down along demand and buy more, while sellers move down along supply and offer less. The gap closes at the crossing. A complete answer names **who acts and why**, not just "it goes to equilibrium."

> [!question] 2. Discrimination  
> For the **red onion** market, classify each event as a shift of demand, a shift of supply or only a movement along a curve. Give the direction.
>
> - a. Fertilizer becomes much cheaper.
> - b. White onions, a replacement, double in price.
> - c. Buyers buy fewer red onions *because* red onions became dearer.
> - d. News spreads that red onions will be far dearer next week.

> [!check]- Answer & Why
>
> - **a.** Supply shifts right, because growing costs less and more can be offered at every price.
> - **b.** Demand for red onions shifts right, because households switch toward them. The white onion's price is not on this market's axis.
> - **c.** Movement along demand, because the only cause given is the good's own price.
> - **d.** Demand is likely to shift right today as buyers stock their kitchens early. Supply is likely to shift left today as sellers hold some back. Price rises. Quantity is ambiguous.

> [!question] 3. Novel transfer: a currency crisis  
> A currency has a price too. In early 1997, one Thai baht cost about $0.04 (25 baht to the dollar), and the government was holding it there. Then many holders decided to **sell** baht for dollars.
>
> Which curve in the market for baht mainly shifts? What must the government do to keep the price at $0.04? What happens if it can no longer do so?

> [!check]- Answer & Why  
> **Supply of baht shifts right**, because more baht are offered at every price. At $0.04 there is now a surplus. To stop the price falling, the government must buy the surplus baht itself, paying with dollars. It can do that only while it has dollars it is able to spend.
>
> When it stops, the price falls toward the new clearing level. Thailand gave up the fixed rate in July 1997, and by January 1998 a dollar cost more than 50 baht, so one baht was worth less than $0.02. A fixed rate like this is called a **peg**. The real crisis had more causes than this diagram shows, and later units build them.

> [!question] 4. Novel transfer: a tariff  
> A country that both produces and imports steel puts a tax on **imported** steel. In the domestic steel market, what happens to price, total quantity bought and the amount domestic mills produce?

> [!check]- Answer & Why  
> Importers need a higher price to offer the same amount, so **total supply shifts left**. The price rises and the total quantity bought falls.
>
> Domestic mills **produce more**, but their own supply line has not shifted. They move **along** it in response to the higher price. So local producers can gain while buyers of steel pay more. This assumes that the country's purchases do not change the world price and that nothing else changes, including other countries' responses.

> [!question] 5. Spiral link: real versus nominal  
> Onions rise from ₱80 to ₱100 while the general price index rises from 100 to 110. By about what percent did the **real** price of onions rise?

> [!check]- Answer & Why  
> In base-year pesos, the new price is $100 \times \frac{100}{110} \approx 90.9$. Compared with 80, that is a rise of about **13.6%**, not 25%.
>
> Part of the nominal rise is general inflation. The rest shows that onions became dearer **relative to other things**, which is what a market-specific cause such as a typhoon would help explain.

### Retention Anchors

**Primitives**

- **Demand:** the whole price-to-quantity-bought relationship.
- **Supply:** the whole price-to-quantity-offered relationship.
- **Market-clearing price:** quantity demanded equals quantity supplied.
- **Shift or movement:** something else changed, or the own price changed.

**Causal edges**

- Shortage → price pushed up.
- Surplus → price pushed down.
- Event → shift → gap at old price → new price → movement along the other curve.
- Legal price limit → no shift, but planned buying and selling can stay unequal.

**Refuted**

- ~~A good's own price shifts its demand.~~ It moves buyers along the line.
- ~~Sellers alone set prices from costs.~~ Costs shape supply, and supply meets demand.

**The one question to carry forward:** *What changed, whose plans did it change first, and at which prices?*

## Tubs and Taps: Stocks and Flows

## Tubs and Taps: Stocks and Flows

### Advance Organizer

You already know how to separate a **level** from its **rate of change**. This unit applies that idea to money and goods across a whole economy.

In 1997, Thailand's central bank (the public institution in charge of the country's money) had promised to keep its currency, the baht, at a nearly fixed price in US dollars. To keep that promise, it spent heavily from its stockpile of dollars. On 2 July 1997 it gave up and let the price move.

To read an episode like that, you need two different questions:

- **How much is there right now?** For example, how many dollars are left.
- **How fast is it coming in or going out?** For example, how many dollars leave each month.

The same split sits underneath news about government borrowing, household saving and trade. The next unit uses it to record what people own and owe.

### Entry Prediction

Two terms first:

- A government's **budget deficit** is the amount by which its spending exceeds its revenue (mostly taxes) during a year.
- Government **debt** is the total amount it owes at a particular moment.

> [!question] Commit before reading on  
> The US federal deficit fell from about $1.08 trillion in 2012 to about $0.44 trillion in 2015. (These are government budget years, which run October to September.)
>
> Over 2013 to 2015, did federal debt **(a)** fall, **(b)** stay about the same, or **(c)** rise? Write down your choice and one reason.

> [!check]- Answer & Why  
> **(c) It rose every year.** The figures below are rounded and count debt owed to lenders outside the federal government's own accounts.
>
| Budget year | Deficit during the year | Debt at year end |
| --- | --- | --- |
| 2012 | $1.08 trillion | $11.3 trillion |
| 2013 | $0.68 trillion | $12.0 trillion |
| 2014 | $0.48 trillion | $12.8 trillion |
| 2015 | $0.44 trillion | $13.1 trillion |
>
> A smaller deficit still meant spending more than revenue. The government kept borrowing, only less than before. The yearly rise in debt does not exactly equal the deficit, for reasons covered under "boundary conditions" below.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: A concrete stockpile

Picture a central bank defending a fixed currency price, as Thailand did. The numbers here are invented for illustration.

It starts with **$30 billion** in its stockpile. In month 1, $4 billion comes in and $9 billion goes out. So $5 billion more left than arrived, and $25 billion remains.

Think of a bathtub. The water in the tub is the stockpile. The tap adds dollars and the drain removes them.

<!-- tapestry-visual:start id=ch00.it05.v1 -->
![Side view of a bathtub with a tap adding water, a drain removing water, and the water level marked as the stock.](Attachments/ch00_it05_v1.jpg)
*The level changes only as water enters or leaves.*
<!-- tapestry-visual:end id=ch00.it05.v1 -->

The mapping is this: **water level → amount held now; tap → amount coming in per month; drain → amount going out per month.**

The analogy has limits. A fuller tub is not automatically good: more dollars in a stockpile is a bigger cushion, but more debt means more owed. Also, a tap and drain ignore the water level, while people may rush to pull dollars out *because* they see the stockpile running low.

#### Step 2: The same story as a table and a chain

All figures are in billions of dollars.

| Month | Held at start | Coming in | Going out | In minus out | Held at end |
| --- | --- | --- | --- | --- | --- |
| 1 | 30 | 4 | 9 | −5 | 25 |
| 2 | 25 | 3 | 10 | −7 | 18 |
| 3 | 18 | 5 | 7 | −2 | 16 |

```mermaid
flowchart LR
    A["Start: 30"] -->|"Month 1: 4 in, 9 out"| B["End month 1: 25"]
    B -->|"Month 2: 3 in, 10 out"| C["End month 2: 18"]
    C -->|"Month 3: 5 in, 7 out"| D["End month 3: 16"]
```

Boxes are amounts at a moment. Arrows are what happened between moments. Look at month 3: less went out than in month 2, yet the stockpile **still fell**.

#### Step 3: The general rule

- A **stock** is a quantity measured **at one moment**, such as "$25 billion at the end of month 1."
- A **flow** is a quantity measured **over a period**, such as "$9 billion during month 1."
- **Accumulation** is the building up (or running down) of a stock as flows add up period after period. The end of one period is the start of the next.

$$
\text{Stock at end} = \text{Stock at start} + \text{Inflow} - \text{Outflow}
$$

The quantity $\text{Inflow} - \text{Outflow}$ is called the **net flow**. Over three months:

$$
16 = 30 + (-5) + (-7) + (-2)
$$

This rule assumes that inflows and outflows are the only things changing the stock.

### Worked Example: From Deficits to Debt

An invented country, Verano, starts Year 1 owing **$200 billion**. Assume that it borrows to cover any deficit, uses any surplus to repay debt, and that nothing else changes the debt. A **surplus** means revenue exceeds spending.

**Step 1: Find the flow for Year 1.** Revenue is 50 and spending is 70, so the deficit is $70 - 50 = 20$. *Why:* the government paid out 20 more than it collected, and that money had to be borrowed.

**Step 2: Add the flow to the starting stock.** $200 + 20 = 220$. *Why:* the new borrowing is owed on top of what was already owed.

**Step 3: Carry the stock forward.** Year 2 starts at 220, not at 200. *Why:* a new year does not erase what is owed.

**Step 4: Repeat.**

| Year | Revenue | Spending | Deficit (flow) | Debt at end (stock) |
| --- | --- | --- | --- | --- |
| 1 | 50 | 70 | 20 | 220 |
| 2 | 55 | 67 | 12 | 232 |
| 3 | 60 | 65 | 5 | 237 |
| 4 | 66 | 63 | −3 (surplus of 3) | 234 |

**Step 5: Read the direction.** Debt rose in Years 1 to 3 although the deficit shrank each year. It fell only in Year 4, when there was a surplus.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 360" role="img" aria-label="Verano debt rises for three years while the deficit shrinks, then falls in the surplus year" font-family="sans-serif" font-size="12">  
<title>Verano: shrinking deficit, rising debt (svg_diagram)</title>  
<text x="10" y="16" fill="currentColor" font-size="14" font-weight="bold">Verano: shrinking deficit, rising debt (svg_diagram)</text>  
<text x="10" y="35" fill="currentColor">Debt: stock, billion dollars (axis starts at 190)</text>  
<line x1="60" y1="160" x2="585" y2="160" stroke="currentColor" stroke-width="1" />  
<polyline points="90,136 210,88 330,59 450,47 560,54" fill="none" stroke="`#d9822b`" stroke-width="3" />  
<g fill="`#d9822b`"><circle cx="90" cy="136" r="5" /><circle cx="210" cy="88" r="5" /><circle cx="330" cy="59" r="5" /><circle cx="450" cy="47" r="5" /><circle cx="560" cy="54" r="5" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="90" y="126">200</text><text x="210" y="78">220</text><text x="330" y="49">232</text><text x="450" y="37">237</text><text x="560" y="44">234</text><text x="90" y="176">Start</text><text x="210" y="176">End Y1</text><text x="330" y="176">End Y2</text><text x="450" y="176">End Y3</text><text x="560" y="176">End Y4</text></g>  
<text x="10" y="202" fill="currentColor">Deficit: flow, billion dollars per year</text>  
<line x1="60" y1="300" x2="585" y2="300" stroke="currentColor" stroke-width="1" />  
<g fill="`#4a90d9`"><rect x="120" y="220" width="60" height="80" /><rect x="240" y="252" width="60" height="48" /><rect x="360" y="280" width="60" height="20" /></g>  
<rect x="475" y="300" width="60" height="12" fill="`#2e9e6b`" />  
<g fill="currentColor" text-anchor="middle"><text x="150" y="214">20</text><text x="270" y="246">12</text><text x="390" y="274">5</text><text x="505" y="327">surplus 3</text><text x="150" y="350">Year 1</text><text x="270" y="350">Year 2</text><text x="390" y="350">Year 3</text><text x="505" y="350">Year 4</text></g>  
</svg>

Dots sit at **moments** (stocks). Bars sit **between** moments (flows).

### Your Turn: Faded Examples

**Income** is what you receive over a period. **Wealth** here means the savings you have built up, measured at a moment.

> [!question] Faded Example 1: Finish Mara's savings  
> Mara starts January with $2,000 saved. Nothing else changes her savings besides income and spending.
>
| Month | Start | Income | Spending | End |
| --- | --- | --- | --- | --- |
| Jan | 2,000 | 3,000 | 2,600 | 2,400 |
| Feb | 2,400 | 3,000 | 3,500 | ? |
| Mar | ? | 3,200 | 2,900 | ? |
>
> Fill in the blanks. Then label income and wealth as stock or flow.

> [!check]- Answer & Why  
> February ends at $2{,}400 + 3{,}000 - 3{,}500 = 1{,}900$. March starts at 1,900 because a stock carries forward. It ends at $1{,}900 + 3{,}200 - 2{,}900 = 2{,}200$.
>
> **Income is a flow** (dollars per month). **Wealth is a stock** (dollars on a date). February shows that wealth can fall even while income is arriving, because spending was larger.

> [!question] Faded Example 2: Work backward to a flow  
> A government's debt goes from $90 billion to $104 billion during a year. It repaid $6 billion of old debt that year. Nothing else changed the debt.
>
> How much did it newly borrow? Under the borrow-to-cover-the-gap assumption, what was its deficit?

> [!check]- Answer & Why  
> Write the rule with new borrowing $B$ unknown: $104 = 90 + B - 6$, so $B = 20$.
>
> The deficit is $104 - 90 = 14$ billion. Borrowing (20) is larger than the deficit (14) because 6 of it replaced debt that was repaid. The **change** in debt is what matches the deficit here.

### First-Principles Mechanism & Misconceptions

#### Why the rule works

A stock is what has been left behind by past flows. It changes when more enters than leaves, or more leaves than enters. So the sign of the net flow sets the **direction**, and its size sets the **speed**.

| Net flow into the stock | What the stock does |
| --- | --- |
| Positive and growing | Rises faster |
| Positive but shrinking | Still rises, more slowly |
| Zero | Stays the same |
| Negative | Falls |

For government debt, a deficit is a positive net flow into the "owed" tub.

#### Misconception 1: "Deficit and debt mean the same thing"

> [!question] Predict  
> Government A has a deficit of $80 billion this year and debt of $100 billion. Government B has a deficit of $5 billion and debt of $900 billion. Which **owes** more? Which **added** more this year?

> [!check]- Answer & Why  
> **Refute:** B owes far more (900 against 100), but A added far more this year (80 against 5). One word could not answer both questions.
>
> **Repair:** A deficit is this period's flow. Debt is the accumulated stock.

#### Misconception 2: "Shrinking the deficit shrinks the debt"

> [!question] Predict  
> Debt is $400 billion at the start of the year. Last year's deficit was $50 billion, and this year's is $30 billion. What is the debt at the end of this year? Assume nothing else changes it.

> [!check]- Answer & Why  
> **Refute:** It is $400 + 30 = 430$ billion. The tempting answer, 380, subtracts the $20 billion improvement from the debt. That improvement is a slowdown in filling, not draining.
>
> **Repair:** A smaller deficit slows debt growth. Under these assumptions, only a surplus reduces debt.

#### Boundary conditions

**Values can change without a flow.** Suppose a government owes 1 billion US dollars but counts its debt in pesos. The **exchange rate** is the price of one currency in another. At 50 pesos per dollar, the debt is 50 billion pesos. At 60 pesos per dollar, it is 60 billion pesos. It rose by 10 billion pesos with no new borrowing. This matters greatly in currency crises.

The fuller rule is:

$$
\text{Stock at end} = \text{Stock at start} + \text{Inflow} - \text{Outflow} + \text{Change in value}
$$

**Reported deficits may not capture every borrowing need.** A government might also borrow to add to its cash on hand or to lend to students, in ways the deficit figure does not fully count. This is why the US table did not match exactly.

**Same arithmetic does not mean same situation.** The rule applies to households and governments alike. It does *not* show that they have the same ways of handling debt. That is a separate question for later.

### Contrasting Cases

To classify something, ask two questions. **Is it a quantity that can pile up or move from place to place?** If so, **is it measured at a moment or over a period?**

| Case | Type | Why |
| --- | --- | --- |
| A retiree's $500,000 of savings today | Stock | Amount held at a moment |
| A new doctor's $15,000 monthly pay | Flow | Amount received per month |
| A country's dollar stockpile on 1 July | Stock | Amount held on a date |
| A country's trade deficit for 2025 | Flow | Imports minus exports over a year |
| **Non-example:** 60 pesos per dollar | Neither | It is a price, not a pile of pesos or dollars |

The first two rows show that high income does not guarantee high wealth. The new doctor may have saved very little so far.

A **trade deficit** means a country bought more from abroad (imports) than it sold abroad (exports) during a period. The word "deficit" alone does not show an economic loss, because the buyers received goods and services in return. Whether it creates trouble depends partly on how it is paid for, which needs tools from later units.

### Exit Check (Unassisted Production)

Answer from memory before opening each explanation.

> [!question] 1. Mechanism recall  
> Write the rule linking a stock to its flows. Then explain in one or two sentences how debt can rise while the deficit falls.

> [!check]- Answer & Why  
> End stock = start stock + inflow − outflow (plus any change in value). A falling deficit that is still above zero still adds to debt, only by less each period.

> [!question] 2. Discrimination  
> Label each as stock, flow or neither:  
> (a) a government's debt on 30 June, (b) its deficit last year, (c) a country's imports in March, (d) a family's savings on 31 December, (e) the price of a loaf of bread.

> [!check]- Answer & Why  
> (a) **Stock**, measured on a date. (b) **Flow**, built up over a year. (c) **Flow**, counted over a month. (d) **Stock**, held at a moment. (e) **Neither**: a price may be quoted at a moment, but it is not an accumulated quantity of anything.

> [!question] 3. Novel transfer  
> A central bank holds $24 billion. Each month $5 billion comes in and $9 billion goes out. After 2 months, new rules cut the outflow to $7 billion per month.
>
> (a) How much is left 3 months after the new rules begin? (b) Did the rules stop the drain? (c) If these flows continue, how many more months until the stockpile is empty?

> [!check]- Answer & Why  
> (a) After 2 months: $24 - 2(4) = 16$. After 3 more: $16 - 3(2) = 10$ billion.
>
> (b) **No.** Outflow still exceeds inflow by 2 per month, so the rules only slowed the drain.
>
> (c) $10 / 2 = 5$ months. In a real crisis, flows may not stay constant. Fear of an empty stockpile can speed up withdrawals.

> [!question] 4. Spiral link: level and rate of change  
> A graph of government debt over time is still rising but getting flatter. Assuming only borrowing and repayment change the debt, what is happening to the deficit?

> [!check]- Answer & Why  
> The deficit is **positive but shrinking**. Debt is the level. The deficit is its rate of change, which shows up as the slope. An upward slope means debt is being added, and a flatter slope means less is added each period.

### Retention Anchors

**Primitives**

- **Stock:** how much, at a moment.
- **Flow:** how much, over a period.
- **Accumulation:** flows building up or running down a stock over time.

**Causal edges**

- Inflow greater than outflow → stock rises.
- Outflow greater than inflow → stock falls.
- Deficit covered by borrowing → debt rises.
- Smaller but positive deficit → debt rises more slowly.
- Price of a currency moves → value of a foreign-currency debt can change without new borrowing.

**Refuted misconceptions**

- ~~Deficit and debt are the same.~~ One is a flow, the other a stock.
- ~~A shrinking deficit shrinks the debt.~~ Debt keeps growing while the deficit is above zero, other things equal.
- ~~Any "deficit" is proof of a loss.~~ First ask what flowed in each direction.

## Two Sides of Every Claim: Balance Sheets

## Two Sides of Every Claim: Balance Sheets

### Advance Organizer

**A real puzzle.** For years Thailand held its currency, the baht, at a nearly fixed price of about 25 baht per US dollar. This kind of arrangement is called a **currency peg**. Many Thai companies borrowed dollars during that time. On 2 July 1997 the peg was abandoned, and by January 1998 one dollar cost more than 50 baht.

Some of those companies became far poorer **without borrowing a single extra dollar**. By the end of this unit you will be able to show how, on paper.

**Goal.** Record a loan, a purchase, or a repayment for *both* parties, so that each party's records still balance.

**You already have (Tubs and Taps).** A *stock* is an amount at one moment, like water in a tub. A *flow* is movement over a period, like water through a tap. Here you will list stocks at one moment, then watch transactions change them.

**Use this procedure when** someone lends, borrows, buys, sells, or repays, or when the value of something owned or owed changes.

> [!question] Entry Prediction  
> Maya has $800 in cash. Sam has $100 in cash and $400 of tools. Neither owes anything. Maya lends Sam $500 in cash.
>
> Right after the loan, how much richer or poorer is each of them? Write down two numbers before opening the answer.

> [!check]- Answer & Why  
> **Neither is richer or poorer. Both changes are $0.**
>
> The tempting answer is "Sam +$500, Maya −$500" because it follows only the cash. But Sam now **owes** $500, which offsets his extra cash. Maya is now **owed** $500, which replaces the cash she gave up. A loan changes *what* each person holds, not *how much* each is worth.

### Conceptual Why + Worked Example

#### Three words

- An **asset** is something of value that you own or are owed: cash, tools, a house, money a friend must pay you.
- A **liability** is something you owe to someone else: a loan to repay, an unpaid bill.
- **Net worth** is what would be left of your assets after subtracting everything you owe.

$$
\text{Net worth} = \text{Assets} - \text{Liabilities}
$$

Rearranged, this gives the rule every sheet obeys:

$$
\text{Assets} = \text{Liabilities} + \text{Net worth}
$$

A **balance sheet** is a list of these three things for one party at one moment. A **T-account** is that list drawn in two columns: assets on the left, liabilities and net worth on the right. The two column totals must be equal.

Sam before the loan:

| Sam's assets |  | Sam's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash | $100 | Liabilities | $0 |
| Tools | $400 | Net worth | $500 |
| **Total** | **$500** | **Total** | **$500** |

Net worth is not a pile of money stored somewhere. It is the **leftover** after the subtraction. Sam's net worth is $500, but he has only $100 in cash.

#### Matching entries across parties

A **claim** is a right to be paid by someone else. Every debt has two ends: the borrower's **liability** and the lender's **asset**. They are one claim seen from two sides, so they appear and change by the same amount. This is what **matching entries** means.

```mermaid
flowchart LR
    subgraph M["Maya, the lender"]
        MC["Asset: cash down 500"]
        ML["Asset: owed by Sam up 500"]
    end
    subgraph S["Sam, the borrower"]
        SC["Asset: cash up 500"]
        SL["Liability: owes Maya up 500"]
    end
    MC -->|"cash moves"| SC
    ML <-->|"same claim, two sides"| SL
```

#### The procedure

1. **Start:** write each party's sheet before the event. *Why: you can only record a change against a starting stock.*
2. **Name what moves:** for each party, what is gained, given up, newly owed, or paid off? *Why: a transaction usually touches two items on each sheet.*
3. **Judge net worth from the story:** did this party get richer or poorer, or only swap one thing for another? *Why: if you simply calculate net worth as the leftover, the sheet will balance even when an entry is wrong.*
4. **Check twice:** each sheet balances, and each debt shows the same amount on both sides.

#### Worked example, event 1: the loan

Maya lends Sam $500 in cash.

| Maya's assets |  | Maya's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (800 − 500) | $300 | Liabilities | $0 |
| Owed by Sam | $500 | Net worth | $800 |
| **Total** | **$800** | **Total** | **$800** |

| Sam's assets |  | Sam's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (100 + 500) | $600 | Owes Maya | $500 |
| Tools | $400 | Net worth | $500 |
| **Total** | **$1,000** | **Total** | **$1,000** |

**Why:** Maya swapped cash for a claim. Sam's assets and liabilities both grew by $500, so the leftover did not move.

#### Event 2: a purchase

Sam pays $300 cash for a workbench from Lee, a carpenter. Lee had listed the bench as an asset worth $300 and had nothing else.

| Sam's assets |  | Sam's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (600 − 300) | $300 | Owes Maya | $500 |
| Tools | $400 | Net worth | $500 |
| Workbench | $300 |  |  |
| **Total** | **$1,000** | **Total** | **$1,000** |

| Lee's assets |  | Lee's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (0 + 300) | $300 | Liabilities | $0 |
| Workbench (300 − 300) | $0 | Net worth | $300 |
| **Total** | **$300** | **Total** | **$300** |

**Why:** each side swapped one asset for another of equal recorded value. No one owes anything new. Maya is not part of this event, so her sheet is untouched.

#### Event 3: a repayment

Sam pays Maya $200 of what he owes.

| Maya's assets |  | Maya's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (300 + 200) | $500 | Liabilities | $0 |
| Owed by Sam (500 − 200) | $300 | Net worth | $800 |
| **Total** | **$800** | **Total** | **$800** |

| Sam's assets |  | Sam's liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash (300 − 200) | $100 | Owes Maya (500 − 200) | $300 |
| Tools | $400 | Net worth | $500 |
| Workbench | $300 |  |  |
| **Total** | **$800** | **Total** | **$800** |

**Why:** repaying is not a loss. Sam gives up $200 of cash and also sheds $200 of debt. Maya receives $200 of cash and gives up $200 of her claim.

#### What does change net worth?

Net worth changes when assets and liabilities do **not** move by the same net amount. Suppose a customer pays Sam $50 cash for a finished repair. Sam's cash and net worth each rise $50. The customer's cash and net worth each fall $50, because the customer now has a working bike but no asset for the repair work that we record here. A broken tool or a gift would also change net worth.

#### Is your bank account a box of your cash?

Ana hands $100 in notes to her bank, and the bank adds $100 to her account.

| Party | Asset change | Liability change | Net worth change |
| --- | --- | --- | --- |
| Ana | Cash −$100; owed by bank +$100 | None | $0 |
| Bank | Cash +$100 | Owes Ana +$100 | $0 |

The notes are now **the bank's asset**, mixed with its other cash. They are not held in a box with Ana's name on it. The number in her account records **what the bank owes her**. It is her asset and the bank's liability: matching entries again.

### Faded Example

> [!question] Fill the blanks  
> Noor has $250 cash and owes nothing. Ben has $50 cash and an oven he lists at $400, and owes nothing.
>
> **Event A:** Noor buys the oven for $400. She pays $100 now and will pay $300 later.
>
> **Noor after A (done for you)**
>
| Assets |  | Liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash | $150 | Owes Ben | $300 |
| Oven | $400 | Net worth | $250 |
| **Total** | **$550** | **Total** | **$550** |
>
> **1. Ben after A (your turn)**
>
| Assets |  | Liabilities + net worth |  |
| --- | --- | --- | --- |
| Cash | ____ | Liabilities | ____ |
| Owed by Noor | ____ | Net worth | ____ |
| Oven | ____ |  |  |
| **Total** | ____ | **Total** | ____ |
>
> **2. Event B:** Noor pays Ben $100 of what she owes. Write both new sheets.

> [!check]- Answer & Why  
> **1. Ben after A:** cash $150, owed by Noor $300, oven $0, total $450. Liabilities $0, net worth $450, total $450.
>
> His net worth is unchanged: he gave up a $400 oven and received $100 cash plus a $300 claim. The claim equals Noor's liability.
>
> **2. After B**
>
| Party | Assets | Liabilities | Net worth |
| --- | --- | --- | --- |
| Noor | Cash $50 + oven $400 = $450 | $200 | $250 |
| Ben | Cash $250 + owed by Noor $200 = $450 | $0 | $450 |
>
> **Why:** the repayment shrinks Noor's cash and debt together. For Ben it turns part of a claim into cash. Neither net worth moves.

### Boundary Conditions & Failure Modes

- **Balancing does not prove you are right.** If Sam records the $500 loan as cash +$500 and net worth +$500, his sheet balances but is wrong. The missing debt shows up when you compare it with Maya's sheet.
- **Not every asset has a matching liability.** A claim on someone does. A bicycle you own does not: nobody owes it to you.
- **A sale can change net worth.** If Lee had listed the bench at $200 and sold it for $300, Lee's net worth would rise by $100. In this unit, the buyer records a purchase at the price paid, and the seller removes the value previously listed.
- **Values can change with no transaction.** If a house or a foreign currency changes price, net worth can change while nobody pays anyone.
- **Use one unit.** You cannot add dollars to baht. Convert first, at the exchange price on the date of the sheet.
- **Net worth can be negative.** This happens when liabilities exceed assets. The equation still holds, with a minus sign.
- **The sheet does not say whether payment will happen.** It records what is owed. Judging how likely payment is, or how that differs between a household and a government, needs more than this bookkeeping.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Starting sheets, with no liabilities:
>
> - Tomas: $1,500 cash.
> - Uma: $200 cash.
> - Vic: a scooter listed at $500.
>
> In order: (1) Tomas lends Uma $1,000 in cash. (2) Uma buys Vic's scooter for $700 cash. (3) Uma repays Tomas $250.
>
> Write each person's final sheet. Whose net worth changed, and at which event? Then answer a friend who says, "A debt only shows up for the person who owes it."

> [!check]- Answer & Why
>
| Party | Final assets | Final liabilities | Final net worth |
| --- | --- | --- | --- |
| Tomas | Cash $750 + owed by Uma $750 = $1,500 | $0 | $1,500 |
| Uma | Cash $250 + scooter $700 = $950 | Owes Tomas $750 | $200 |
| Vic | Cash $700 | $0 | $700 |
>
> Only **Vic's** net worth changed: it rose $200 at event 2, because he sold something listed at $500 for $700. The loan and repayment were swaps for Tomas and Uma. Uma's purchase was a swap too, under the rule that she records the scooter at the price paid.
>
> **Reply to the friend:** Uma's $750 liability is also Tomas's $750 asset. Leave it off his sheet and $750 of what he is worth disappears.

> [!question] Transfer: when a peg breaks  
> A simplified Thai property company owns buildings worth 3,000 million baht. It owes a US bank $80 million. It has no other assets or debts.
>
> The exchange price moves from 25 to 50 baht per dollar. Hold the baht value of the buildings fixed. No money changes hands.
>
> 1. Find the company's net worth in baht before and after.
> 2. What happens to the dollar amount on the US bank's sheet?

> [!check]- Answer & Why
>
| Company (million baht) | At 25 per dollar | At 50 per dollar |
| --- | --- | --- |
| Assets: buildings | 3,000 | 3,000 |
| Liability: $80 million owed | 2,000 | 4,000 |
| Net worth | **+1,000** | **−1,000** |
>
> **1.** The baht price of a dollar rose 100%, so the debt measured in baht rose 100%. The assets did not rise with it, and net worth fell by 2,000 million baht.
>
> **2.** The bank is still owed **$80 million**. In dollars, the matching claim has the same size as before. In baht, both the claim and the debt are now 4,000 million, so the entries still match.
>
> The bank may now doubt that it will be paid in full, but that is a separate judgment about the claim's value. The key mechanism is a **currency mismatch**: owning things valued in one currency while owing in another.

### Retention Anchors

**Decision triggers**

- Someone lends or borrows: record a claim on **both** sheets.
- Someone repays: shrink the cash and the claim on both sheets.
- Someone buys or sells: track what each gives up and receives.
- A price or exchange price moves: revalue what is affected, then recompute net worth.

**Invariants**

- On every sheet, Assets = Liabilities + Net worth.
- Every debt is a liability for one party and an equal asset for another.
- Swapping things of equal value leaves net worth unchanged.

**Error traps**

- "More cash means richer." Check what is now owed.
- "Repaying makes me poorer." The debt shrinks along with the cash.
- "It balances, so it is correct." Compare with the other party's sheet and with the story.
- "My account holds my cash." It records what the bank owes you.

## IOUs Over Time: Interest, Rollover, and Default

## IOUs Over Time: Interest, Rollover, and Default

### Advance Organizer

In 2010, Greece's government had IOUs coming due. An **IOU** ("I owe you") is a written promise to pay. Lenders would provide new loans to replace the old ones only on much harsher terms, and some became unwilling to lend at all. To follow that kind of crisis, you need to know what happens to a promise between the day it is made and the day it falls due.

**Where this sits:** this is the last unit of the toolkit chapter, just before the question of where money comes from.

**What you already have:**

- **Percent and percentage points:** a rise from 10% to 20% is 10 percentage points, but a 100 percent change.
- **Balance sheets:** an IOU is an asset to the lender and a liability to the borrower.
- **Rearranging:** if $x \times a = b$, then $x = b/a$.

**The problem this unit solves:** what is a future payment worth today, and what happens when a borrower cannot pay from money on hand?

> [!question] Entry Prediction  
> Mia holds an IOU that promises her $110 one year from now. New loans that are just as safe have been paying 10%. Today they start paying 20%. Her borrower is as reliable as before.
>
> If Mia sells the IOU today, will a buyer pay **more**, **less**, or **the same** as yesterday? Write down your reason.

> [!check]- Answer & Why  
> **Less.** The IOU still pays $110, but a buyer can now turn each $1 into $1.20 elsewhere. The buyer therefore needs to put up less money to end with $110. The price falls from $100 to about $91.67, as derived below.

---

### Concrete-to-Abstract Model

#### Step 1: Trace one loan

Ana lends Ben $100. Ben signs an IOU promising $110 in one year.

| When | Ana (lender) | Ben (borrower) |
| --- | --- | --- |
| Today | Hands over $100, receives the IOU | Receives $100, owes on the IOU |
| In one year | Receives $110 | Pays $110 |

The extra $10 is **interest**, the payment for using someone else's money. The **interest rate** is that payment for one year as a share of the amount borrowed:

$$
\text{interest rate} = \frac{110 - 100}{100} = 0.10 = 10\%
$$

So a one-year loan follows this rule:

$$
\text{amount lent} \times (1 + \text{rate}) = \text{payment due}
$$

#### Step 2: The due date arrives

Suppose Ben has only $10 to spare when the $110 falls due. He borrows a new $100 from Cara and pays Ana $100 plus his $10.

This is a **rollover**: replacing a debt that has come due with new borrowing. Ana is fully paid. Ben still owes an amount (a stock) of $100, now to Cara.

If nobody will lend to him in time, Ben cannot pay what he promised. That is a **default**: failing to make a promised payment in full and on time.

```mermaid
flowchart TD
    A["Old IOU comes due"] --> B{"Enough money on hand to pay it all?"}
    B -- "Yes" --> C["Pay it. That debt is gone"]
    B -- "No" --> D{"Will a lender give a new loan in time?"}
    D -- "Yes, and it covers the gap" --> E["Rollover: new loan helps pay the old one"]
    D -- "No" --> F["Default: the promise is broken"]
    E --> G["New IOU at today's terms"]
    G -. "later comes due" .-> A
```

Greece shows both branches. In May 2010 it turned to euro-area governments and the International Monetary Fund (IMF, an organisation of member countries that lends to governments in difficulty) for loans. In 2012, most privately held Greek government IOUs were exchanged for new ones, cutting the amount promised by 53.5%. Rating agencies, firms that grade borrowers' reliability, treated this as a default.

#### Step 3: What is the IOU worth today?

Return to Mia's promise of $110. To price it, ask one question:

> **What sum, lent today at the going rate, would grow into this payment?**

The **going rate** is the rate now available on new loans of the same safety and length. **Today's price of a future payment** is the sum that answers the question:

$$
\text{price} \times (1 + \text{rate}) = \text{payment}
$$

Divide both sides by $(1 + \text{rate})$:

$$
\text{price} = \frac{\text{payment}}{1 + \text{rate}}
$$

Why would buyers and sellers settle there? Take a going rate of 10%.

- **At a price of $105,** a buyer gets $110 next year. Lending that $105 elsewhere would give $115.50, so the buyer refuses.
- **At a price of $95,** the IOU turns $95 into $110, far better than the $104.50 available elsewhere. Competing buyers bid the price up.
- **At $100,** both routes give $110.

Now change only the going rate, holding the promise and its safety fixed:

| Going rate | Calculation | Price today |
| --- | --- | --- |
| 5% | $110 / 1.05$ | $104.76 |
| 10% | $110 / 1.10$ | $100.00 |
| 20% | $110 / 1.20$ | $91.67 |

```mermaid
flowchart LR
    A["Going rate rises"] --> B["Money lent today grows into more"]
    B --> C["Less money is needed to reach the same payment"]
    C --> D["Price of the old IOU falls"]
```

**The invariant:** for a fixed payment that is sure to arrive, a higher going rate means a lower price today. A lower going rate means a higher price.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: a city's one-year IOUs

A city borrows $1,000 at 5\%. Each year it has $50 of tax money left over after its other spending. Just after it borrows, the going rate jumps to 8% and stays there.

**1. Find the promise.** $1000 \times 1.05 = 1050$.  
*Why:* the rate agreed at the start fixes what the city must pay.

**2. Reprice the IOU.** $1050 / 1.08 \approx 972.22$.  
*Why:* a buyer now compares it with new loans paying 8%. The lender's asset could be sold for $27.78 less, while the city still owes $1,050.

**3. Reach the first due date.** The city pays $50 itself and borrows $1,000 to cover the rest.  
*Why:* $1,050 is due and only $50 is on hand. The new loan carries the new 8% rate.

**4. Reach the second due date.** The city owes $1000 \times 1.08 = 1080$. With $50 on hand, it must borrow $1,030.  
*Why:* interest is now $80, which is $30 more than the city can cover. The debt grows.

The city has not defaulted. It will default if lenders refuse the new loan and it cannot find the money another way, such as by raising taxes or cutting spending.

#### Your turn

> [!question] Faded Practice  
> A port company borrows $2,000 for one year at 4\%, so it promises **$2,080**. It has $80 to spare each year. Just after it borrows, the going rate rises to 6% and stays there.
>
> 1. What is today's price of the IOU?
> 2. How much must the company borrow at the first due date?
> 3. How much must it borrow at the second?

> [!check]- Answer & Why
>
> 1. $2080 / 1.06 \approx$ **$1,962.26**. The promise is fixed, but buyers now require growth at 6%.
> 2. $2080 - 80 =$ **$2,000**. Its spare money covers only the interest, so the original amount is rolled over.
> 3. $2000 \times 1.06 = 2120$, then $2120 - 80 =$ **$2,040**. The new rate creates $120 of interest, and the $40 it cannot cover is added to the debt.

#### Repair 1: "A safe borrower must pay every debt down to zero"

Rollover can be routine. Take a company that owns a toll bridge, borrows $1,000 at 5\%, and reliably earns $200 a year after costs. It can pay the $50 interest and replace the $1,000 each time it falls due. The debt stays level and every lender is paid as promised.

This is also why a government's debt differs from a typical household's. A person's working life ends, so lenders expect repayment within it. A government has no planned end date and can roll over debt for generations.

That does not make rollover guaranteed. Each due date depends on someone being willing to lend, and Greece shows that a government can lose that willingness. Judge safety by whether the borrower can keep meeting payments and attracting lenders, not by whether the debt ever reaches zero.

#### Repair 2: "My IOU keeps its value when rates rise"

Keep three numbers separate, using Mia's case:

| Number | Before | After rates go from 10% to 20% |
| --- | --- | --- |
| Amount promised in one year | $110 | $110 |
| Going rate on new loans | 10% | 20% |
| Price a buyer pays today | $100 | $91.67 |

If Mia keeps the IOU and Ben pays, she still receives $110. But $100 lent today would now return $120. Her old promise is less attractive, and its resale price shows that. If she counts the IOU at resale value on her balance sheet, her net worth falls even though no payment has been missed.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A friend says: "The borrower will definitely pay, so this IOU cannot lose value." Explain the mistake in two or three sentences without using a formula.

> [!check]- Answer & Why  
> Certain payment protects **what arrives on the due date**, not what someone will pay for the promise today. If new, equally safe loans start paying more, buyers can reach the same future sum by putting up less money. They will buy the old IOU only if its price falls enough to match.

> [!question] 2. Stretch the time  
> An IOU pays $121 in **two** years and nothing before then. The going rate, per year, rises from 10% to 20%. Using compound growth, find both prices. Is the percent fall larger or smaller than for Mia's one-year IOU?

> [!check]- Answer & Why  
> Ask what sum grows into $121 over two years: $\text{price} \times (1 + \text{rate})^2 = 121$.
>
> - At 10%: $121 / 1.21 = 100$.
> - At 20%: $121 / 1.44 \approx 84.03$.
>
> The price falls about **16%**, compared with about 8.3% for the one-year IOU. The buyer is stuck with the old, lower rate of growth for two years instead of one, so a bigger price cut is needed to make up for it.

> [!question] 3. Read a government's trouble  
> A government has a large IOU due next month and cannot pay it from money on hand. It also has other IOUs outstanding, including one paying 500 million in a year. Lenders who accepted 4% now demand 25% because they doubt they will be repaid. Find the old price and new price of the one-year IOU, then trace what could happen next month.

> [!check]- Answer & Why
>
> - **Price:** $500 / 1.04 \approx 480.77$ million before, and $500 / 1.25 = 400$ million after. Here the required rate rose because of doubt about this borrower, and a higher required rate still means a lower price.
> - **Next month:** it could roll over at a much higher rate, find a lender such as the IMF, raise taxes or cut spending if that can be done in time, or default.
> - **Trade-off:** rolling over avoids missing a payment now but makes later payments larger. Spending cuts or tax rises put the burden on people today. Default reduces or delays what is paid, but lenders lose and future borrowing is likely to become harder.

---

### Retention Anchors

**Core ideas**

- **Interest rate:** one year's interest as a share of the amount borrowed.
- **Rollover:** new borrowing replaces debt that has come due.
- **Default:** a promised payment is not made in full and on time.
- **Today's price:** the sum that would grow into the future payment at the going rate.

**Causal links**

- Higher going rate → lower price of an existing fixed promise.
- Higher rate at rollover → more interest to pay → possibly more borrowing.
- No money on hand and no willing lender → default.
- Greater doubt about repayment → higher rate demanded → lower price.

**Boundaries**

- $\text{price} = \text{payment} / (1 + \text{rate})$ covers one payment one year away. For two years, divide by $(1 + \text{rate})^2$.
- Compare loans of the same safety and length.
- The price result assumes the promised payment is fixed. An IOU whose payments adjust with the going rate behaves differently.
- A rise in rates changes an old IOU's price, not its promised payment.

## Chapter 0 Synthesis: Pretraining: Tools for Reading an Economy

This chapter gives you one routine for reading economic news: **check the number, find what changed, then trace who now has, owes or must pay more.**

### Cross-Unit Mental Model Map

```mermaid
graph TD
    EV["Something changes"] -->|"shifts"| SD["Supply or demand"]
    SD -->|"moves"| PR["Market price"]
    LIM["Legal price limit"] -->|"can block adjustment"| GAP["Lasting shortage or surplus"]
    SD --> GAP

    PR -->|"many prices together"| IDX["Price index"]
    IDX -->|"converts nominal to"| REAL["Real value"]

    FL["Flows: income, spending, borrowing"] -->|"accumulate into"| ST["Stocks: cash, goods, debt"]
    ST -->|"recorded on"| BS["Balance sheet: A = L + NW"]
    PR -->|"revalues items on"| BS

    RATE["Going interest rate"] -->|"higher rate lowers"| IOU["Price of old fixed IOU"]
    IOU -->|"revalues"| BS
    RATE -->|"sets cost of"| ROLL["Rollover"]
    ROLL -->|"interest adds to"| FL
    ROLL -->|"if no money and no lender"| DEF["Default"]
    DOUBT["Doubt about repayment"] -->|"raises rate demanded"| RATE

    READ["Reading tools: unit, start value, base, graph axes"] -->|"check every number in"| REAL
    READ --> ST
    READ --> PR
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Percentage points** vs **percent change** | You want the gap between two percentages | You want the change relative to the starting value | Calling a move from 4% to 6% "up 2%" |
| **Level** vs **rate of change** | You ask how high something is | You ask how fast it is moving | Reading lower inflation as lower prices |
| **Nominal** vs **real** | You need the actual money amount, such as a fixed payment due | You compare buying power across years | Treating record pay as record living standards |
| **Shift** vs **movement along** a curve | Something other than the good's own price changed plans | The good's own price changed | Saying a higher price "reduced demand" |
| **Stock** vs **flow** | The amount is measured at a moment | The amount is measured over a period | Expecting a smaller deficit to shrink the debt |
| **Swap** vs **change in net worth** | Items of equal value trade places, as in repaying principal | A value changes with nothing equal to offset it | Thinking borrowed cash makes you richer |
| **Promised payment** vs **today's price** of an IOU | You ask what is owed on the due date | You ask what the claim is worth now | Saying higher rates cut the payment on a fixed IOU |
| **Moving together** vs **causing** | You are only describing a pattern | You have checked direction, third factors and shared trends | Drawing a causal story from two rising lines |

### Interleaved Practice Set

> [!question] Problem 1: The record debt  
> A headline says, "Town debt hits record high." Debt rose from 200 million to 210 million over a year. Residents' total yearly income rose from 400 million to 500 million. The price index went from 125 to 140. The debt changed only through new borrowing and repayment.
>
> 1. What was the town's deficit for the year?
> 2. What happened to real debt?
> 3. What happened to debt as a share of income, in points and in percent?

> [!check]- Answer & Why
>
> 1. **The deficit was 10 million.** It is a flow, and it equals the rise in the stock of debt here.
> 2. **Real debt fell.** It went from 200 ÷ 125 × 100 = **160** to 210 ÷ 140 × 100 = **150**, a fall of 6.25%.
> 3. **The share fell from 50% to 42%.** That is **8 percentage points**, or **16%**.
>
> **Why:** The headline is true in nominal terms. It leaves out that prices and income both grew faster than the debt.

> [!question] Problem 2: The raise that looked big enough  
> A chart shows yearly inflation of 10%, then 6%, then 3%. Over the same three years, Mia's yearly pay rose from 30,000 to 36,000. Her friend says, "Prices came down, and your 20% raise beat the 19% inflation."
>
> Find both mistakes. Can Mia buy more than before?

> [!check]- Answer & Why  
> **Mistake 1:** Prices did not come down. Inflation stayed positive, so the price level rose every year, only more slowly.
>
> **Mistake 2:** The yearly rates should not be added. Multiply the growth factors: 1.10 × 1.06 × 1.03 = **1.20098**, a rise of about 20.1%.
>
> Mia's real pay in starting-year prices is 36,000 ÷ 1.20098 ≈ **29,975**. She can buy very slightly **less** than before.
>
> **Why:** A small compounding gap reverses the conclusion.

> [!question] Problem 3: One rate, two balance sheets  
> Eli owes Dana 1,050, due in one year. When the going rate was 5%, this IOU was worth 1,000. Dana also has 200 in cash and owes a bank 700. The going rate for loans of the same safety and length now jumps to 12%.
>
> 1. What happens to Dana's net worth?
> 2. Does Eli now owe less?
> 3. If Eli must borrow the whole 1,050 for another year at 12% to repay Dana, what interest will he owe?

> [!check]- Answer & Why
>
> 1. The IOU is now worth 1,050 ÷ 1.12 = **937.50**.
>
| Dana | Before | After |
| --- | --- | --- |
| Cash | 200 | 200 |
| IOU from Eli | 1,000 | 937.50 |
| Bank debt | 700 | 700 |
| **Net worth** | **500** | **437.50** |
>
> The IOU fell 6.25%, but Dana's net worth fell **12.5%**, because her bank debt did not shrink.
>
> 2. **No.** He still owes 1,050 on the due date. If both sheets use today's price, his liability is recorded at 937.50, but the promised payment is unchanged.
> 3. **126** in interest (12% of 1,050). His first loan cost 50.
>
> **Why:** A higher rate lowers the value of an old fixed promise and raises the cost of a new one.

> [!question] Problem 4: The calm-looking price line  
> A poor harvest hits a rice market. The government caps the price at 50 per sack, and a chart shows a flat line at 50. Each month, buyers want 1,000 sacks and farmers offer 700. The government releases 300 sacks a month from a reserve of 900 sacks and imports 200 a month to refill it.
>
> 1. Does the flat line show that nothing changed?
> 2. How long does the reserve last?
> 3. What happens then?

> [!check]- Answer & Why
>
> 1. **No.** The harvest shifted supply to the left. The cap stopped the price from rising, so the pressure appears as a gap of 300 sacks between planned buying and farmers' planned selling.
> 2. The reserve loses 300 − 200 = 100 sacks a month, so it lasts **9 months**, other things equal.
> 3. Only the 200 imported sacks can be added to the harvest each month. That leaves a **shortage of 100 sacks a month**.
>
> **Why:** A flat price level can hide a falling stock.

### Novel Transfer Challenge

> [!question] The bakery with a foreign loan  
> A bakery in a country that uses crowns borrows 1,000 dollars for one year at 10% interest. At the time, 1 dollar costs 20 crowns. It spends the 20,000 crowns on an oven and also holds 5,000 crowns in cash.
>
> A year later:
>
> - 1 dollar costs 24 crowns.
> - Yearly sales have risen from 30,000 to a "record" 33,000 crowns.
> - The price index has risen from 100 to 112.
> - Cash is 6,000 crowns, and the oven is still valued at 20,000.
> - The loan and interest are due today.
>
> 1. Did real sales rise?
> 2. How many crowns are now due? How much of the increase over the original 20,000 comes from interest, and how much from the exchange price?
> 3. Compare net worth at the start and now.
> 4. The bakery pays all its cash and asks to roll over the rest, in dollars, at 15%. How much is rolled over, and what is next year's interest? What if the lender refuses?

> [!check]- Answer & Why  
> **1. No.** 33,000 ÷ 112 × 100 ≈ **29,464**, a real fall of about 1.8%.
>
> **2. 26,400 crowns** are due (1,100 dollars × 24). The increase is 6,400 crowns, or 32%:
>
> - **2,000** is interest, measured at the old exchange price.
> - **4,400** is the exchange price change applied to all 1,100 dollars (1,100 × 4).
>
> **3.** Net worth turned negative.
>
| Bakery | Start | One year later |
| --- | --- | --- |
| Cash | 5,000 | 6,000 |
| Oven | 20,000 | 20,000 |
| Dollar debt, in crowns | 20,000 | 26,400 |
| **Net worth** | **5,000** | **−400** |
>
> **4.** After paying 6,000, the bakery still owes 20,400 crowns, which is **850 dollars**. Interest at 15% is **127.50 dollars**, or 3,060 crowns if the exchange price stays at 24.
>
> If the lender refuses and no one else will lend, the bakery **defaults**. It owns an oven, but an oven is not money on hand.
>
> **Why:** "Record sales" and more cash both look like good news. Real sales fell, and the debt grew in crowns without any new borrowing. Negative net worth may also raise the lender's doubts, which would push up the rate demanded or end the lending.


# Where Money Comes From

## The Northern Rock Queues (2007): What Is in Your Account?

## The Northern Rock Queues (2007): What Is in Your Account?

### Advance Organizer

This chapter asks where money comes from. It starts with the money you probably use most, the balance in a bank account.

In September 2007, people queued outside branches of Northern Rock, a British bank that mainly made **mortgages** (long-term loans to buy homes). It was the first run on the ordinary savers' deposits of a UK bank since Victorian times. The news that the bank had sought emergency help from the Bank of England (the country's **central bank**, the state's bank that issues banknotes) broke on the evening of 13 September. Over a few days, £4.6 billion was withdrawn. [Select Committee on Treasury Fifth Report +2](https://publications.parliament.uk/pa/cm200708/cmselect/cmtreasy/56/5603.htm)

The queues raise a simple question: if the money was "in the bank", why was there any problem handing it back?

**Refresher from ch00.it06:** a balance sheet lists **assets** (what you own or are owed) and **liabilities** (what you owe). **Net worth** is assets minus liabilities.

**Three new ideas**

- **Deposit:** a bank's promise to pay you.
- **Cash versus deposit money:** notes and coins, compared with that promise.
- **Bank run:** many depositors demanding payment together, each partly because others might.

> [!question] Entry Prediction  
> On Monday you pay £500 in notes into your account. On Thursday, what do you have?
>
> A. Your £500 in notes, stored for you in the vault (the bank's strongroom)  
> B. A right to be paid £500 by the bank  
> C. A share of whatever notes are in the vault

> [!check]- Answer & Why  
> **B.** The notes become the bank's property. In exchange, the bank owes you £500. A is how a locked storage box works, not an account. C is also wrong: your claim is for a fixed £500, however many notes the bank holds that day.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: at the counter

You hand over £500. The teller does not label an envelope with your name. The notes join the bank's other cash and may go to the next customer.

What changed is the record:

| Who | Assets | Liabilities |
| --- | --- | --- |
| You | Cash −£500, deposit +£500 | No change |
| The bank | Cash +£500 | Deposit owed to you +£500 |

Your asset is the bank's liability.

- **Cash** is the physical note or coin. You can hand it to someone without using your bank.
- **Deposit money** is a recorded promise by a bank. You can spend it without turning it into notes. If you and a shop use the same bank, paying by card lowers what the bank owes you and raises what it owes the shop.

In English law this has long been settled: in *Foley v Hill* (1848), money paid into a bank was held to become the banker's, leaving the customer as a creditor (someone who is owed).

#### Representational: a small bank

This bank is invented, with round numbers. It is not Northern Rock's balance sheet.

| Assets |  | Liabilities and net worth |  |
| --- | --- | --- | --- |
| Cash | £10m | Deposits, payable on demand | £92m |
| Loans | £90m | Net worth | £8m |
| **Total** | **£100m** | **Total** | **£100m** |

**On demand** means the depositor can ask for payment at any time. The loans are different: borrowers repay them gradually, over years.

#### Worked Example: £50m is demanded

Suppose the bank cannot borrow from anyone. To raise cash quickly it must sell loans, and buyers offer only 80p for each £1 of loans. A buyer is paying today's price for future payments, and a buyer with little time to check them offers less. All figures below are in £ millions.

| Step | Cash | Loans | Deposits | Net worth |
| --- | --- | --- | --- | --- |
| Start | 10 | 90 | 92 | 8 |
| 1. Pay 10 from cash | 0 | 90 | 82 | 8 |
| 2. Sell 25 of loans, pay 20 | 0 | 65 | 62 | 3 |
| 3. Sell 25 of loans, pay 20 | 0 | 40 | 42 | **−2** |

**Why each step happens**

1. Paying from cash lowers assets and liabilities equally, so net worth does not change.
2. To raise 20 at a price of 0.80, the bank must sell $20 / 0.80 = 25$ of loans. It gives up 25 of assets to cancel only 20 of debt, so it loses 5.
3. The same sale loses another 5. Net worth is now negative: the bank owes more than it owns.

The bank began with £8m to spare. The hurried selling **created** a £10m loss.

#### Faded Example: your turn

A bank has cash of £6m, loans of £54m, deposits of £54m and net worth of £6m. Loans can be sold quickly for 75p per £1. Depositors demand £21m.

- Step 1: £6m is paid from cash. Deposits fall to £48m and net worth stays £6m.
- Step 2: the remaining demand is £15m.

> [!question] Complete steps 3 and 4  
> 3. What value of loans must be sold?  
> 4. What are the loans, deposits and net worth afterwards?

> [!check]- Answer & Why  
> **3.** $15 / 0.75 = 20$, so £20m of loans.
>
> **4.** Loans are $54 - 20 = 34$. Deposits are $48 - 15 = 33$. Net worth is $34 - 33 = 1$ (all in £ millions).
>
> Net worth fell by £5m because £20m of assets paid off only £15m of promises. Just £3m more in withdrawals would require selling £4m of loans and would wipe out the last £1m.

#### Abstract: the rule

Let $D$ be deposits payable on demand, $C$ cash, $L$ loans, and $p$ the price received per £1 of loans sold in a hurry. With no outside help, the bank cannot pay everyone if:

$$
D > C + pL
$$

For the small bank, $92 > 10 + 0.8 \times 90 = 82$. It is exposed even though its net worth starts positive.

### First-Principles Mechanism & Misconceptions

#### Why a run feeds itself

Depositors are paid in the order they ask. Early ones receive every pound. Late ones face a bank with less to pay them from.

So you do not need to believe the bank's loans are bad. It can be enough to believe that **other people will withdraw first**.

```mermaid
flowchart TD
    A["Depositors fear they may not be paid"] --> B["Many ask for cash at once"]
    B --> C["Cash runs out"]
    C --> D["Assets must be turned into cash at a discount"]
    D --> E["Net worth falls"]
    E --> A
    B --> F["Others see the queues"]
    F --> A
```

Look again at the end of the worked example. The bank owes £42m and holds £40m of loans that would fetch only £32m in a hurry. Someone will go short, and nobody wants to be last.

#### Misconception 1: "My cash is in the vault"

- **Predict:** if this were true, every depositor could be paid on the same afternoon.
- **Refute:** the small bank owes £92m and holds £10m in cash.
- **Repair:** you hold a **claim** on the bank (a right to be paid), backed by all its assets, most of which are not cash.

This unit does not explain how those loans came to exist. The next one does, so do not yet assume that a bank simply collects notes and hands them to borrowers.

#### Misconception 2: "Only a bank that has lost everything can suffer a run"

- **Predict:** if this were true, a bank with positive net worth would be safe.
- **Refute:** the small bank started £8m in the positive and still could not survive heavy withdrawals.
- **Repair:** "owns more than it owes" and "can pay what is demanded today" are separate tests.

#### What actually happened at Northern Rock

The trouble began before the queues. The bank relied heavily on money from large investors and other institutions; savers' deposits were only 23 percent of its liabilities by the summer of 2007. In August, those other sources dried up, so the bank could not roll over (replace) borrowing as it had planned. [websites.umich.edu](https://public.websites.umich.edu/~kathrynd/ReflectionsonModernBankRuns_PU.pdf)

The authorities stated publicly that the bank was still solvent, meaning its assets covered its debts, and that its loans were of good quality. Withdrawals surged anyway. It received emergency loans from the Bank of England, so it did not follow the loan-selling steps in our model. On 17 September the government announced that it would put in place arrangements to guarantee retail deposits, meaning ordinary savers' money. That stopped the queues, though withdrawals did not end completely. The bank was taken into public ownership in February 2008. [nao](https://www.nao.org.uk/wp-content/uploads/2009/03/0809298.pdf)

#### Boundary conditions

A run is less dangerous when assets can be turned into cash at close to full value ($p$ near 1), when the bank holds more cash, or when depositors must wait before withdrawing. It also matters whether someone trusted will lend to the bank or promise that depositors will be paid.

### Contrasting Cases

| Case | What you have | Can a rush cause failure to pay? | Deciding feature |
| --- | --- | --- | --- |
| **Northern Rock, 2007** | Claim on a bank | Yes | Payment due sooner than assets bring in cash |
| **Fixed two-year deposit** | Claim payable on a set date | Much less quickly | No right to immediate payment, assuming no early withdrawal |
| **Silicon Valley Bank, 2023** | Claim on a bank | Yes: about $42 billion was requested in one day | Online requests need no queue. This bank also had large losses on its assets |
| **Non-example: locked storage box** | Your own notes, stored | No | The notes were never the firm's to use |
| **Non-example: busy payday** | Claim on a bank | Normally not | Expected withdrawals, with no fear driving people to get out first |

A queue alone does not make a run, and a run does not need a queue.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a bank that owns more than it owes can still end up unable to pay.

> [!check]- Answer & Why  
> Its deposits can be demanded now, but most of its assets pay over years. When cash runs out, it must sell assets quickly for less than their previous value. Those losses can use up its net worth. A good answer includes both the **timing gap** and the **discounted sale**.

> [!question] 2. Discrimination  
> Which is exposed to a run?
>
> A. A firm that stores each customer's gold bar in a numbered locker  
> B. A club that owes members their savings on request and has most of its assets in three-year loans  
> C. A firm that borrowed money it need not repay for five years, with no earlier exit for lenders

> [!check]- Answer & Why  
> **B.** It combines promises payable now with assets that pay later. In A, each bar still belongs to its customer. In C, lenders cannot demand repayment today, although the firm could still default in five years.

> [!question] 3. Novel transfer  
> A company owes 500 investors £1,000 each, repayable on any day. It holds £50,000 in cash and office buildings valued at £500,000. A quick sale would bring 70% of that value. Is its net worth positive? Could it pay everyone at once?

> [!check]- Answer & Why  
> It owes $500 \times £1{,}000 = £500{,}000$ and owns £550,000, so net worth is **+£50,000**.
>
> A rushed sale raises $0.70 \times £500{,}000 = £350{,}000$. With cash, that is £400,000, which leaves it **£100,000 short**. It is not a bank, but it has the same weakness, so each investor has a reason to leave first.

> [!question] 4. Spiral link (ch00.it06)  
> You withdraw £300 in notes. What happens to your net worth and the bank's?

> [!check]- Answer & Why  
> **Neither changes.** You swap one asset (deposit) for another (cash). The bank loses £300 of assets and £300 of liabilities. It does have less cash for the next request, which net worth alone does not show.

### Retention Anchors

**Primitives**

- Deposit = a bank's promise to pay; your asset, its liability.
- Cash = notes and coins; deposit money = a spendable bank promise.
- Bank run = a rush to be paid before others drain what is available.

**Causal edges**

- Immediate promises + slow assets → exposure.
- Fear of others withdrawing → more withdrawals.
- Hurried sales at a discount → losses → more fear.

**Refuted**

- "Each depositor's cash sits in the vault."
- "A run can only hit a bank that has already lost everything."

**Next Steps:** ch01.it02 moves to the other side of the bank's balance sheet and examines what happens when a bank makes a loan.

## The Loan That Creates Its Own Deposit

## The Loan That Creates Its Own Deposit

### Advance Organizer

**Where you are:** Chapter 1, *Where Money Comes From*. This is unit 9 of 54.

**What you bring:**

- From *The Northern Rock Queues*: your bank balance is the bank's **promise to pay you**. It is your asset and the bank's liability.
- From *IOUs Over Time*: a loan is a promise to repay, usually with interest, and the borrower might default.

**The problem to solve:** if a deposit is a bank's promise, what brings a *new* one into existence, and what makes one disappear? You will need this later to trace how central-bank decisions and inflation shocks travel through an economy.

> [!question] Entry Prediction  
> Harbour Bank's savers have £100,000 in their accounts. The bank now lends £10,000 to Maya, a baker, by adding it to her account. Immediately afterwards, which is true?
>
> - **A.** Savers' balances fall by £10,000 in total, so total deposits are unchanged.
> - **B.** Savers' balances are unchanged, so total deposits rise to £110,000.
> - **C.** Total deposits fall to £90,000 because money has been lent out.
>
> Choose one and say *what caused* the result.

> [!check]- Answer & Why  
> **B.** No saver is told that their balance has shrunk. Each can still spend the full amount. Maya can now spend £10,000 too. The bank created her balance by making a new promise to pay, in exchange for her new promise to repay.
>
> **A** describes moving existing money from one person to another. **C** treats deposits as a pile of notes that gets smaller when lending happens.

### Concrete-to-Abstract Model

#### A real episode

In 2014 the Bank of England (the UK's central bank, a public institution at the centre of the money system) published an article called *Money creation in the modern economy*. It said that a familiar account, in which banks wait for savers' deposits and then lend them out, does not describe how lending works. Instead, **the act of lending creates a deposit**.

The article also reported that bank deposits made up about 97% of the UK's broad money (defined below) at the end of 2013. Notes and coins were only the small remainder.

#### The grounded case

Maya needs a £10,000 oven. Harbour Bank approves a loan. No one carries cash anywhere and no saver's account is touched. The bank records two things at once:

1. Maya owes the bank £10,000. This is an **asset** for the bank.
2. The bank owes Maya £10,000, shown as her balance. This is a **liability** for the bank.

A **loan-created deposit** is the new account balance that appears because a bank has made a loan.

To record this we use a **T-account**: a two-column record with what someone **owns** (assets) on the left and what they **owe** (liabilities) on the right.

Compare the two stories in the picture. In **"Mistaken story: cash moves"**, a saver's cash travels to the borrower. In **"Actual bank lending"**, a **new loan** appears under **bank assets** and a **new deposit** appears under **bank liabilities**, together.

<!-- tapestry-visual:start id=ch01.it02.v1 -->
![Left, a crossed-out scene of a saver's cash passing to a borrower. Right, a bank ledger with a new loan under assets and an equal new deposit under liabilities, appearing together.](Attachments/ch01_it02_v1.jpg)
*A bank loan does not have to move a saver's money: the loan and a matching deposit are recorded together.*
<!-- tapestry-visual:end id=ch01.it02.v1 -->

#### From one loan to the whole money stock

**Broad money** is the cash and bank deposits held by households and businesses. It counts what the public can use as money. Cash sitting inside a bank is not counted. Official measures differ somewhat between countries, but this core is enough here.

Broad money is a **stock**, an amount at a moment in time. In *Tubs and Taps* terms, it is the water in the tub:

- New bank lending is the **tap**, a flow that adds money.
- Repaying the **principal** (the amount borrowed, not counting interest) is the **drain**, a flow that removes it. This is **money destruction on repayment**.

```mermaid
flowchart LR
  L["New bank loans<br/>flow: pounds per month"] -->|"create deposits"| M[("Broad money<br/>stock: pounds at a date")]
  M -->|"cancel deposits"| R["Principal repaid<br/>flow: pounds per month"]
  S["Payments between people"] -. "move deposits, total unchanged" .-> M
```

**The invariant** (the rule that stays true): when a bank lends, its loan asset and the public's deposits rise by the same amount. When principal is repaid from a deposit, both fall by the same amount.

Considering only lending and repayment, with everything else held equal:

$$
\Delta \text{Broad money} = \text{new bank loans} - \text{principal repaid}
$$

Here $\Delta$ means "change in".

### Worked -> Faded Practice + Misconception Repair

#### The four-step method

1. Name the event and who is involved.
2. For each party, record what changes in its assets and liabilities.
3. Check each party: change in assets minus change in liabilities equals change in net worth.
4. Count the change in the **public's** cash plus deposits.

#### Worked example: Maya's loan from birth to repayment

At the start, the public holds £5,000 in cash and £100,000 in deposits, so broad money is **£105,000**. Maya has no deposit yet, and everyone here banks at Harbour.

**Step 1: the loan is made**

| Harbour Bank: assets | Harbour Bank: liabilities |
| --- | --- |
| Loan to Maya **+£10,000** | Maya's deposit **+£10,000** |

| Maya: assets | Maya: liabilities |
| --- | --- |
| Deposit **+£10,000** | Loan owed **+£10,000** |

*Why:* two promises are exchanged. Neither party is richer, because each gains an asset and an equal liability. Broad money rises to **£115,000**, because the bank's promise can be spent as money and Maya's promise to the bank cannot.

**Step 2: Maya buys the oven from Sam**

Maya's deposit falls by £10,000 and Sam's rises by £10,000. Maya now owns an oven instead of a deposit.

*Why it matters:* broad money stays at **£115,000**. Spending moves money to someone else. Maya still owes the loan.

**Step 3: Maya sells £2,500 of bread**

Customers' deposits fall by £2,500 and Maya's rises by £2,500. Broad money is still **£115,000**.

**Step 4: Maya repays £2,000 of principal**

| Harbour Bank: assets | Harbour Bank: liabilities |
| --- | --- |
| Loan to Maya **−£2,000** | Maya's deposit **−£2,000** |

| Maya: assets | Maya: liabilities |
| --- | --- |
| Deposit **−£2,000** | Loan owed **−£2,000** |

*Why:* Maya uses the bank's promise to her to cancel part of her promise to the bank. Both promises shrink. Broad money falls to **£113,000**. Her net worth does not change at this step, since she gives up £2,000 of assets and sheds £2,000 of debt.

#### Faded practice

> [!question] Faded step 1: a new loan  
> Broad money is £113,000. Harbour lends Leo £6,000 for a van.
>
| Harbour Bank: assets | Harbour Bank: liabilities |
| --- | --- |
| Loan to Leo +£6,000 | Leo's deposit +£6,000 |
>
> Write **Leo's** two entries and the new level of broad money. Then say what happens to broad money when Leo pays the £6,000 to a van seller at Harbour.

> [!check]- Answer & Why  
> Leo's assets: deposit **+£6,000**. Leo's liabilities: loan owed **+£6,000**. His net worth is unchanged.
>
> Broad money rises to **£119,000** because a new spendable bank promise exists. Paying the van seller leaves it at £119,000, since the deposit only changes owner.

> [!question] Faded step 2: repayment  
> Leo later receives £1,500 from customers and uses it to repay principal. Write **both** ledgers for the repayment, and give the new level of broad money. You are starting from £119,000.

> [!check]- Answer & Why
>
| Party | Assets | Liabilities |
| --- | --- | --- |
| Harbour Bank | Loan to Leo −£1,500 | Leo's deposit −£1,500 |
| Leo | Deposit −£1,500 | Loan owed −£1,500 |
>
> Broad money falls to **£117,500**. Receiving the £1,500 from customers did not change the total. The repayment did, because it cancelled £1,500 of deposits.

#### Misconception repair 1: "Banks just lend out savers' deposits"

**Test it against the ledger.** If Maya had been given savers' money, some saver's balance should have fallen. None did. Her deposit is an additional one.

**Contrast case:** suppose your friend lends you £100 by bank transfer. Her deposit falls £100 and yours rises £100. Broad money is **unchanged**, because she handed over money that already existed. A bank is different because its own promise *is* money.

**Do not over-correct.** Deposits still matter to banks, and banks cannot create money without limit. A borrower has to want the loan, the bank has to be willing to make it, and there are further constraints covered later. Why a bank cares about keeping deposits starts with what happens when Maya pays someone at a *different* bank, which is the next unit.

#### Misconception repair 2: "Repaid principal piles up, ready to be lent again"

**Look for the pile.** At Step 4 the bank gained no new asset. Its loan asset fell by £2,000 and its debt to Maya fell by £2,000. There is no £2,000 set aside anywhere.

The bank may well lend again, but that next loan records a **new** loan and a **new** deposit. It does not draw on a stored heap of repayments.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A classmate says, "When Maya repays, she hands money to the bank, so the bank has that money and the total stays the same." Explain the error in two or three sentences, naming both sides of the bank's ledger.

> [!check]- Answer & Why  
> Repaying from a deposit does not transfer a spendable object into a bank store. The bank's **asset** (the loan) falls, and its **liability** (Maya's deposit) falls by the same amount. The deposit was part of broad money and nothing replaces it in the public's hands, so broad money shrinks.

> [!question] 2. A new situation  
> In a made-up economy over one year, banks make £80 billion of new loans, borrowers repay £95 billion of principal, and households withdraw £3 billion of cash from their accounts. Considering only these events, how does broad money change, and why?

> [!check]- Answer & Why  
> It **falls by £15 billion**: £80 billion − £95 billion. Banks are still lending, but the drain is running faster than the tap.
>
> The cash withdrawal has no effect on the total. The public's deposits fall by £3 billion and its cash rises by £3 billion, so only the form of money changes.

> [!question] 3. Transfer: same sum, different lender  
> Dan needs £3,000. In case X he borrows it from a bank, which credits his account. In case Y his aunt sends it from her account. For each case, write the lender's and borrower's entries and the change in broad money.

> [!check]- Answer & Why
>
| Case | Lender's entries | Dan's entries | Broad money |
| --- | --- | --- | --- |
| X: bank | Assets: loan +£3,000. Liabilities: Dan's deposit +£3,000 | Assets: deposit +£3,000. Liabilities: debt +£3,000 | **+£3,000** |
| Y: aunt | Assets: deposit −£3,000, IOU from Dan +£3,000 | Assets: deposit +£3,000. Liabilities: debt +£3,000 | **No change** |
>
> Dan's ledger looks the same in both. The difference is on the lender's side. The bank adds a new promise that counts as money, while the aunt swaps money she already had for Dan's IOU, which is not counted as money.

### Retention Anchors

**Core primitives**

- **Loan-created deposit:** a new balance recorded at the same moment as a bank loan.
- **Broad money:** cash and bank deposits held by households and businesses.
- **Money destruction on repayment:** repaying bank-loan principal cancels deposits and loan together.

**Causal edges**

- Bank lends → loan asset and deposit appear → broad money rises.
- Borrower spends → deposit changes owner → broad money unchanged.
- Principal repaid → loan and deposits shrink → broad money falls.
- New lending greater than repayment → broad money grows, other things equal.

**Boundary conditions**

- **Non-bank lending** between friends or family moves existing money and does not create it.
- **Cash withdrawals** swap deposits for cash and leave broad money unchanged.
- **Interest** is not principal. Paying it from a deposit lowers that deposit and raises the bank's net worth. Money returns to the public's accounts when the bank pays it out, for example as staff wages.
- **Default** is not repayment. If Maya defaults after paying Sam, Sam keeps his deposit. The bank loses the loan asset, so its net worth falls.
- **The equation is partial.** Events other than lending and repayment can also change broad money.

## Paying Across Banks: Reserves and Settlement

## Paying Across Banks: Reserves and Settlement

### Advance Organizer

In September 2007, customers of the British bank Northern Rock queued to take their money out. In the first unit you saw that the number in an account is the bank's **promise to pay**. To move that money to a rival, Northern Rock had to hand the rival something it would accept, and another Northern Rock promise would not do.

**Refresher:** when a bank lends, it creates a new deposit, so the loan (the bank's asset) and the deposit (the bank's liability) appear together.

**Goal:** trace a payment from one bank to another, find any funding gap, and show how it closes.

**When to use this procedure:** whenever money moves by bank transfer or card from a customer of one bank to a customer of another. This unit assumes one currency, one central bank, no fees and no banknotes unless stated.

| New term | Plain meaning |
| --- | --- |
| **Central bank** | The bank where ordinary ("commercial") banks hold their own accounts |
| **Central-bank reserves** | The money a commercial bank holds in its account at the central bank (banknotes in its vaults are usually counted too) |
| **Interbank settlement** | The final transfer, normally in reserves, that completes what one bank owes another |
| **Interbank borrowing** | One bank borrowing reserves from another, often **overnight** (repaid the next working day) |

A **balance sheet** lists a bank's assets on one side and its liabilities plus net worth on the other. The two sides are always equal.

> [!question] Entry Prediction  
> Harbour Bank lends Maya £20,000 by creating a deposit. Harbour has only £5,000 of reserves. Maya pays all £20,000 to a builder who banks at Hill Bank.
>
> Can Harbour simply delete Maya's deposit and ask Hill to add £20,000 to the builder's account? Why or why not?

> [!check]- Answer & Why  
> No. Hill would be taking on a new £20,000 promise to the builder, and it needs an asset of equal value in return. That asset is £20,000 of reserves. Harbour has £5,000, so it must obtain at least £15,000 more before the payment can settle.
>
> The tempting wrong step is "Harbour created the money, so it can just send it." Harbour created a promise **of its own**. Hill wants to be paid in something it can use to pay others.

### Conceptual Why + Worked Example

#### Why there are two layers of money

Households and firms hold **deposits** at commercial banks. Commercial banks hold **reserves** at the central bank. A reserve balance is an asset for the commercial bank and a liability of the central bank: the same matching-entries logic, one level up.

<!-- tapestry-visual:start id=ch01.it03.v1 -->
![Two-floor diagram: customers use deposit accounts at Alder and Birch on the ground floor, while the two banks transfer reserves between their central bank accounts on the floor above.](Attachments/ch01_it03_v1.jpg)
*Customers move deposits downstairs; banks settle with reserves upstairs.*
<!-- tapestry-visual:end id=ch01.it03.v1 -->

In the picture, a payment from an **Alder deposit** to a **Birch deposit** on the ground floor needs a matching move from **Alder reserves** to **Birch reserves** upstairs at the **central bank**. The analogy breaks in two places: reserves are entries in a ledger, not tokens in drawers, and they can come "downstairs" as banknotes when a bank's customers withdraw cash.

#### The procedure

1. **Record any new lending.** A loan and a deposit appear together. Reserves do not change.
2. **Find the net outflow.** Payments inside one bank need no reserves. Between banks, take payments out minus payments in (if the system combines them).
3. **Find the gap.** A bank usually wants some reserves left over as a cushion:

   $$
   \text{amount to borrow} = \text{net outflow} + \text{cushion} - \text{reserves held}
   $$

   If the result is zero or negative, no borrowing is needed.
4. **Fund the gap.** Here, by interbank borrowing: reserves move from lender to borrower, and the borrower records a debt.
5. **Settle.** The paying bank loses deposits and reserves. The receiving bank gains both.
6. **Check.** Each balance sheet balances, and total reserves across the banks are unchanged.

#### Worked example: Tern Builders pays Cole Steel

Alder Bank lends **£30m** to Tern Builders. Tern then pays all £30m to Cole Steel, which banks at Birch. Alder wants to keep a **£5m** cushion.

**Step 1: lend.** Alder adds £30m to its loans and £30m to its deposits. Its reserves stay at £10m. *Why:* Tern has no account at the central bank. Alder did not take reserves and hand them to Tern.

**Steps 2 and 3: find the gap.** The outflow is £30m, so Alder must borrow $30 + 5 - 10 = £25\text{m}$. *Why:* the deposit cost nothing in reserves to create, but spending it at another bank does require them.

**Step 4: borrow.** Birch has spare reserves and lends Alder £25m overnight. *Why Birch agrees:* it earns interest. At 3.65% a year, one day costs Alder $25{,}000{,}000 \times 0.0365 \times \frac{1}{365} = £2{,}500$.

**Step 5: settle.** Alder reduces Tern's deposit by £30m and sends £30m of reserves. Birch receives them and credits Cole £30m.

**Step 6: check.**

| Alder Bank (£m) | Start | After lending | After borrowing | After payment |
| --- | --- | --- | --- | --- |
| Reserves | 10 | 10 | 35 | 5 |
| Loans to customers | 90 | 120 | 120 | 120 |
| **Total assets** | **100** | **130** | **155** | **125** |
| Deposits | 90 | 120 | 120 | 90 |
| Owed to Birch | 0 | 0 | 25 | 25 |
| Net worth | 10 | 10 | 10 | 10 |
| **Liabilities + net worth** | **100** | **130** | **155** | **125** |

| Birch Bank (£m) | Start | After lending | After borrowing | After payment |
| --- | --- | --- | --- | --- |
| Reserves | 40 | 40 | 15 | 45 |
| Loan to Alder | 0 | 0 | 25 | 25 |
| Loans to customers | 60 | 60 | 60 | 60 |
| **Total assets** | **100** | **100** | **100** | **130** |
| Deposits | 90 | 90 | 90 | 120 |
| Net worth | 10 | 10 | 10 | 10 |
| **Liabilities + net worth** | **100** | **100** | **100** | **130** |

Total reserves were £50m at the start and are £50m at the end ($5 + 45$). Customer deposits rose from £180m to £210m. That £30m rise in broad money came from the **loan**; neither the interbank borrowing nor the payment changed the total.

```mermaid
sequenceDiagram
    participant T as Tern Builders
    participant A as Alder Bank
    participant CB as Central bank
    participant B as Birch Bank
    participant C as Cole Steel
    A->>T: Step 1 - lend, new deposit of £30m
    B->>CB: Step 2 - lend £25m of reserves to Alder
    CB->>A: Alder reserve account rises £25m
    T->>A: Step 3 - pay Cole £30m
    A->>CB: Send £30m to Birch
    CB->>B: Birch reserve account rises £30m
    B->>C: Cole deposit rises £30m
    A-->>B: Next day - repay £25m plus £2,500
```

#### When payments run both ways

Suppose that on the same day Birch customers also paid Alder customers £22m, and the system settled only the difference (**netting**). Alder's net outflow would be $30 - 22 = £8\text{m}$, and it would need to borrow $8 + 5 - 10 = £3\text{m}$. Some systems net like this; others settle each payment one at a time.

> [!question] Check the two tempting stories  
> Using the Tern example, what is wrong with each claim?
>
> 1. "Alder lent its reserves to Tern."
> 2. "Alder created the money, so it never needed to find any."

> [!check]- Answer & Why
>
> 1. Alder's reserves were £10m both before and after the loan. Tern received a deposit, and it cannot hold a central-bank account. Reserves moved only when a **bank** had to pay a **bank**.
> 2. Alder needed £25m of borrowed reserves once the deposit was spent at Birch. Creating a deposit and keeping it are different things. Deposits that stay, or are replaced by incoming payments, save the bank from having to find reserves elsewhere.

### Faded Example

Cedar Bank lends **£20m** to a bakery chain. The chain pays all of it to an equipment maker at Dune Bank. The same day, Dune customers pay Cedar customers **£6m**. The system nets the payments. Cedar wants a **£4m** cushion, and Dune lends Cedar whatever it needs.

| £m | Cedar start | Dune start |
| --- | --- | --- |
| Reserves | 12 | 30 |
| Loans to customers | 88 | 50 |
| Deposits | 90 | 72 |
| Net worth | 10 | 8 |

> [!question] Fill in the blanks
>
> 1. After lending, Cedar's loans are **108**, its deposits are **110** and its reserves are **___**.
> 2. Cedar's net outflow is **___**.
> 3. Cedar borrows **___** + **___** − **___** = **___**.
> 4. After settlement, Cedar's reserves are **___** and its deposits are **___**.
> 5. After settlement, Dune's reserves are **___** and its deposits are **___**.
> 6. Do total reserves and both balance sheets check out?

> [!check]- Answer & Why
>
> 1. Reserves are **12**. Lending creates a deposit and leaves reserves alone.
> 2. $20 - 6 = $ **£14m**. Incoming payments offset outgoing ones.
> 3. $14 + 4 - 12 = $ **£6m**.
> 4. Reserves: $12 + 6 - 14 = $ **£4m**, exactly the cushion. Deposits: $110 - 20 + 6 = $ **£96m**.
> 5. Reserves: $30 - 6 + 14 = $ **£38m**. Deposits: $72 + 20 - 6 = $ **£86m**.
> 6. Total reserves: $12 + 30 = 42$ before and $4 + 38 = 42$ after.  
>    Cedar: assets $4 + 108 = 112$; liabilities plus net worth $96 + 6 + 10 = 112$.  
>    Dune: assets $38 + 6 + 50 = 94$; liabilities plus net worth $86 + 8 = 94$.
>
> Dune's £6m loan to Cedar stays on Dune's balance sheet as an asset. Dune has swapped reserves for Cedar's promise to repay.

### Boundary Conditions & Failure Modes

| Situation | What changes | Why |
| --- | --- | --- |
| Payer and receiver use the same bank | No reserves move | The bank only relabels which customer it owes |
| A customer withdraws banknotes | The bank loses reserves and deposits, and no other bank's reserve account gains | The bank obtains notes by drawing on its reserves |
| Taxes paid to a government that banks at the central bank | Reserves held by commercial banks fall | The money leaves the commercial banks' accounts |
| The central bank lends to banks or buys assets from them | Total reserves rise | The total is not fixed; the central bank can add to or remove from it |
| The central bank lets banks overdraw during the day | Payments can go out before the funding arrives | Timing shifts, but the shortfall still has to be covered |
| Other banks refuse to lend | Step 4 fails | Spare reserves existing somewhere does not oblige anyone to lend them |

That last row is the dangerous one. A bank can try other ways of **funding** itself, meaning getting reserves in: attracting deposits, selling assets to customers of other banks, or asking the central bank for emergency help. It can also slow its new lending to limit future outflows.

**Back to Northern Rock.** It relied heavily on borrowing from financial markets, with ordinary savers' deposits supplying only a minority of its funding. In August 2007 those markets largely stopped lending to it. Old borrowing kept falling due and could not be rolled over. In September it received emergency support from the Bank of England, and the public queues followed. The withdrawals then added to the outflow of reserves.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: Elm and Fir
>
| £m | Elm | Fir |
| --- | --- | --- |
| Reserves | 8 | 35 |
| Loans to customers | 142 | 85 |
| Deposits | 135 | 108 |
| Net worth | 15 | 12 |
>
> Elm lends **£40m** to Kite Ltd. Kite pays **£15m** to a supplier that banks at Elm and **£25m** to a supplier that banks at Fir. Fir customers pay Elm customers **£10m**. Payments are netted. Elm wants a **£6m** cushion and borrows from Fir.
>
> Find (a) the amount borrowed, (b) both banks' final reserves and deposits, (c) the change in total customer deposits, and (d) one night's interest at 7.3% a year on a 365-day basis.

> [!check]- Answer & Why  
> **(a)** The £15m payment stays inside Elm, so it needs no reserves. Net outflow is $25 - 10 = 15$. Borrowing is $15 + 6 - 8 = $ **£13m**.
>
> **(b)** Elm reserves: $8 + 13 - 15 = $ **£6m**. Elm deposits: $135 + 40 - 25 + 10 = $ **£160m**.  
> Fir reserves: $35 - 13 + 15 = $ **£37m**. Fir deposits: $108 + 25 - 10 = $ **£123m**.
>
> **(c)** Total deposits rise from £243m to £283m, or **£40m**, exactly the new loan.
>
> **(d)** $13{,}000{,}000 \times 0.073 \times \frac{1}{365} = $ **£2,600**.
>
> **Check:** Elm has assets of $6 + 182 = 188$, matched by $160 + 13 + 15 = 188$. Fir has assets of $37 + 13 + 85 = 135$, matched by $123 + 12 = 135$. Total reserves remain £43m.

> [!question] Transfer: no loan in sight  
> A large retailer moves **£50m** of existing deposits from Oak Bank to Pine Bank. Oak holds £20m of reserves and wants to keep £10m. Rumours mean other banks will not lend to Oak.
>
> An Oak director says: "We made no new loan, so nothing needs funding. Anyway, the banking system has exactly as many reserves as yesterday." Assess both sentences and say what Oak could try.

> [!check]- Answer & Why  
> **First sentence: wrong.** The need for reserves comes from the **payment**, whether the deposit came from a new loan or had existed for years. Oak's gap is $50 + 10 - 20 = $ **£40m**. Even with no cushion it would be £30m short.
>
> **Second sentence: true but no help.** Reserves moved to Pine, so the system total is unchanged. Oak cannot use Pine's reserves unless Pine lends them or Oak gets them in exchange for something.
>
> **Options:** win new deposits from other banks' customers, sell assets to buyers who pay from other banks, or seek emergency reserves from the central bank. Cutting new lending may limit later outflows, but by itself it does not produce the £40m needed now.
>
> Broad money is unchanged: the retailer still has £50m, now as Pine's promise instead of Oak's.

### Retention Anchors

| When you see... | Ask... |
| --- | --- |
| "A bank made a loan" | What deposit appeared, and where will it be spent? |
| "Money moved to another bank" | What is the net outflow of reserves? |
| "Banks have plenty of reserves" | Which banks hold them, and will they lend to the one that is short? |
| "A bank cannot borrow" | What other source can bring in reserves, and how quickly? |

**Invariants**

- Lending creates deposits; it does not by itself move reserves.
- A payment between banks moves deposits and reserves together.
- Borrowing between banks moves existing reserves; it creates neither reserves nor broad money.

**Error traps**

- **"Banks lend reserves to households."** Households get deposits or banknotes, not central-bank accounts.
- **"A bank that creates money needs no funding."** It needs reserves when more flows out than it holds.
- **"Banks just lend out savers' deposits."** Lending creates a new deposit. Existing deposits still matter because keeping them keeps reserves from leaving.

**Carry forward:** if a bank can borrow the reserves it lacks, what stops it from lending without limit?

## What Stops Banks Lending Without Limit?

## What Stops Banks Lending Without Limit?

### Advance Organizer

You have seen that a bank creates a new deposit when it makes a loan. You have also seen that banks pay *each other* in **reserves**, which are money in accounts at the central bank.

That raises an obvious problem. If a bank can create money by typing a number into your account, why doesn't it type forever?

The answer tells you what a central bank can and cannot make happen. It bought enormous amounts of assets after the 2008 financial crisis and raised interest rates sharply in 2022. Those actions work through different limits.

**Two quick refreshers**

- A loan is an IOU that charges interest, and **default** means the borrower fails to pay as promised.
- When a payment moves from one bank to another, the paying bank must hand over reserves.

**Four new ideas:** bank capital, capital requirement, creditworthy loan demand, and policy interest rate.

> [!question] Entry Prediction  
> Between mid-2008 and mid-2014, the US central bank (the Federal Reserve, or "the Fed") increased bank reserves about **60-fold**.
>
> What do you think happened to broad money over the same period?
>
> - **A.** It also rose about 60-fold.
> - **B.** It rose, but by only about half.
> - **C.** It did not change at all.
>
> Commit to one answer and give a one-sentence reason.

> [!check]- Answer & Why  
> **B.** Reserves went from roughly $45 billion to roughly $2.8 trillion, while broad money rose only about 50%.
>
> If reserves mechanically set the amount of money, the two should have grown together. Something else must limit lending. A is the natural guess if you picture reserves as raw material that banks automatically turn into loans.

---

### Intuition to Formalism

#### Step 1: One bank, concretely

Harbor Bank is an invented bank. Its **balance sheet** lists what it owns (assets) and what it owes (liabilities). Figures are in millions of dollars.

| What Harbor owns |  | What Harbor owes, and what is left |  |
| --- | --- | --- | --- |
| Reserves | 20 | Deposits (owed to customers) | 108 |
| Loans (IOUs from borrowers) | 100 | **Bank capital** | **12** |
| **Total** | **120** | **Total** | **120** |

**Bank capital** is the bank's net worth: what it owns minus what it owes. It is the owners' stake.

$$
\text{Capital} = 120 - 108 = 12
$$

Capital is **not** a pile of cash in a vault. Reserves are something the bank *has*. Capital measures how much of the bank's assets would be left for the owners after all debts.

Capital matters because it takes losses first. If a loan goes bad, the bank still owes its depositors the same amount, so the owners' stake shrinks.

#### Step 2: The rule on capital

A **capital requirement** is a rule that a bank's capital must be at least a set fraction of its assets.

We will use a simplified rule: **capital must be at least 10% of loans.** Real rules count riskier assets more heavily. The international standard, called Basel III, sets a minimum of 8% of this risk-adjusted total, plus extra cushions.

Harbor has 12 of capital, so the most it can lend is:

$$
\frac{12}{0.10} = 120
$$

It currently lends 100, so it has room for 20 more. Will it use that room?

#### Step 3: The borrowers

A bank cannot lend to nobody. **Creditworthy loan demand** is the amount of borrowing wanted by people and firms who:

1. want to borrow at the current interest rate, **and**
2. look likely enough to repay that the bank will accept them.

Both conditions matter. A person who badly wants money but cannot repay it does not count.

Suppose that at a 5% loan rate, creditworthy borrowers want to owe Harbor exactly 100. The capital rule would allow 120, but there are no good borrowers for the extra 20. **Demand is what stops Harbor here.**

The limit that actually stops you is called the **binding constraint**. The other limit still exists, but you have not reached it.

---

#### Worked Example A: Loan losses

**Event:** A borrower who owes 4 defaults, and Harbor recovers nothing.

**Step 1: Remove the worthless loan.** Harbor "writes it off", meaning it stops counting it as an asset. Loans fall from 100 to 96.

**Step 2: Find who bears the loss.** Depositors are still owed 108. Capital therefore falls from 12 to 8.

Notice that the default did **not** destroy any deposits. The money created by that loan was spent and is still in someone's account. *Repayment* destroys money; *default* destroys capital.

**Step 3: Recalculate the ceiling.**

$$
\frac{8}{0.10} = 80
$$

**Step 4: Compare the limits.** Borrowers still want 100, but the rule allows 80. **Capital now binds.**

**Step 5: Adjust.** Harbor has 96 of loans, which is 16 too many. One way to comply is to collect repayments and not lend that money out again.

|  | Before default | After default | After shrinking |
| --- | --- | --- | --- |
| Reserves | 20 | 20 | 20 |
| Loans | 100 | 96 | 80 |
| Deposits | 108 | 108 | 92 |
| Capital | 12 | 8 | 8 |

The 16 of repayments removes 16 of deposits, so broad money falls. (We assume the repayments come from Harbor's own depositors.)

Harbor could instead raise 1.6 of new capital from owners, since 96 of loans needs 9.6. It could also rebuild capital over time by keeping its profits.

**The causal point:** under a 10% rule, each 1 of lost capital removes 10 of *lending capacity*.

---

#### Worked Example B: A higher policy rate

The **policy interest rate** is a very short-term interest rate that the central bank sets or steers. It anchors what it costs banks to borrow reserves, and what they can earn by holding them.

When it rises, banks' costs and alternatives change, so loan rates usually rise too, though not always one-for-one.

**One household first.** A family earns $40,000 a year and wants a $200,000 home loan. The bank requires yearly interest to be no more than 25% of income, which is $10,000. To keep the arithmetic simple, ignore repaying the principal.

| Loan rate | Yearly interest | Passes the test? |
| --- | --- | --- |
| 3% | $6,000 | Yes |
| 7% | $14,000 | No |

The family's income and wishes are the same, but at 7% this loan is no longer creditworthy. The most it could now borrow is $10,000 ÷ 0.07, or about $143,000.

**Now the whole bank.** Start again from healthy Harbor, with loans of 100 and capital of 12.

1. The policy rate rises, and Harbor's loan rate goes from 5% to 8%.
2. Creditworthy demand falls from 100 to 70.
3. The capital ceiling is still 120, so **demand binds**.
4. Old loans do not vanish overnight. Suppose 20 is repaid this year and only 8 of new loans are made.
5. Loans fall by 12, from 100 to 88. Deposits fall by 12, from 108 to 96.

Lending has not stopped. It is just slower than repayment.

---

#### Step 4: The picture

In the diagram, the downward line shows creditworthy demand at each loan rate. Each vertical line is a capital ceiling. **At a given loan rate, lending heads toward whichever limit you hit first, moving from left to right.**

**Figure (svg_diagram): Which limit does Harbor hit first?**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" style="max-width:100%;height:auto">  
<title>Loan demand and capital ceilings (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="360" fill="`#ffffff`" />  
<line x1="80" y1="300" x2="600" y2="300" stroke="`#222222`" stroke-width="2" />  
<line x1="80" y1="300" x2="80" y2="40" stroke="`#222222`" stroke-width="2" />  
<line x1="80" y1="170" x2="340" y2="170" stroke="`#999999`" stroke-dasharray="3 4" />  
<line x1="80" y1="92" x2="210" y2="92" stroke="`#999999`" stroke-dasharray="3 4" />  
<line x1="427" y1="45" x2="427" y2="300" stroke="`#b42318`" stroke-width="3" />  
<line x1="253" y1="45" x2="253" y2="300" stroke="`#b42318`" stroke-width="3" stroke-dasharray="8 5" />  
<line x1="167" y1="66" x2="513" y2="274" stroke="`#1d4ed8`" stroke-width="3" />  
<line x1="123" y1="118" x2="383" y2="274" stroke="`#1d4ed8`" stroke-width="3" stroke-dasharray="8 5" />  
<circle cx="340" cy="170" r="6" fill="`#111111`" />  
<circle cx="210" cy="92" r="6" fill="`#111111`" />  
<circle cx="210" cy="170" r="6" fill="`#111111`" />  
<circle cx="253" cy="170" r="6" fill="`#111111`" />  
<g font-family="sans-serif" font-size="13" fill="`#111111`">  
<text x="348" y="163" font-weight="bold">A</text>  
<text x="216" y="85" font-weight="bold">B</text>  
<text x="192" y="190" font-weight="bold">C</text>  
<text x="261" y="163" font-weight="bold">D</text>  
<text x="434" y="55" fill="`#b42318`">ceiling 120</text>  
<text x="260" y="55" fill="`#b42318`">ceiling 80</text>  
<text x="505" y="262" fill="`#1d4ed8`">demand</text>  
<text x="270" y="288" fill="`#1d4ed8`">weaker demand</text>  
<text x="52" y="174">5%</text>  
<text x="52" y="96">8%</text>  
<text x="202" y="318">70</text>  
<text x="245" y="318">80</text>  
<text x="330" y="318">100</text>  
<text x="417" y="318">120</text>  
<text x="230" y="345">Total loans (millions of dollars)</text>  
<text x="20" y="28">Loan interest rate</text>  
</g>  
</svg>

| Point | What happened | Lending heads to | Binding limit |
| --- | --- | --- | --- |
| **A** | Starting position | 100 | Demand |
| **B** | Loan rate rises to 8% (movement *along* demand) | 70 | Demand |
| **C** | Borrowers turn cautious at 5% (demand *shifts* left) | 70 | Demand |
| **D** | Losses cut capital to 8 | 80 | Capital |

#### Step 5: The abstract rule

Let $D$ be creditworthy loan demand, $K$ be capital, and $k$ be the required capital fraction.

$$
\text{Capital ceiling} = \frac{K}{k}
$$

$$
\text{Loans head toward the smaller of } D \text{ and } \frac{K}{k}
$$

$$
\text{Change in broad money from bank lending} = \text{New loans} - \text{Repayments}
$$

```mermaid
flowchart TD
    P["Policy rate rises"] --> R["Loan rates rise"]
    R --> D["Creditworthy loan demand is lower"]
    W["Borrowers' prospects worsen"] --> D
    L["Loan losses"] --> K["Bank capital falls"]
    K --> C["Capital ceiling falls"]
    D --> M{"Which limit is smaller?"}
    C --> M
    M --> F["Compare new loans with repayments"]
    F -->|"New loans smaller"| DOWN["Broad money falls"]
    F -->|"New loans larger"| UP["Broad money rises"]
```

---

#### Now you complete one

> [!question] Faded Example: Cedar Bank  
> Cedar has reserves 20, loans 180, deposits 180, and capital 20. The requirement is 10% of loans. Creditworthy demand is 180. Then 6 of loans default with nothing recovered.
>
> 1. Before the default, the ceiling was ___, so the binding limit was ___.
> 2. After the default, loans are ___, deposits are ___, and capital is ___.
> 3. The new ceiling is ___.
> 4. The binding limit is now ___.
> 5. If Cedar complies only by not relending repayments, deposits end at ___.

> [!check]- Answer & Why
>
> 1. Ceiling **200**, so **demand** (180) bound.
> 2. Loans **174**, deposits **180**, capital **14**. The loss falls on owners, not depositors.
> 3. $14 / 0.10 =$ **140**.
> 4. **Capital**, because 140 is below demand of 180.
> 5. Loans must fall by 34, from 174 to 140, so deposits fall from 180 to **146**. Check: reserves 20 + loans 140 = deposits 146 + capital 14.

---

### First-Principles Mechanism & Misconceptions

A loan is worth making only if the bank expects to earn more from it than it costs, including likely losses. Three facts follow.

- **The new deposit can leave.** The borrower spends it, and Harbor may have to send reserves to another bank. Getting or giving up those reserves has a price tied to the policy rate.
- **The loan may not be repaid.** The deposit Harbor promised remains a debt even if the matching IOU becomes worthless.
- **The owners must have enough at stake.** The capital requirement caps lending relative to what can absorb losses.

#### Misconception 1: "Reserves times a fixed multiplier sets the money supply"

> [!question] Predict  
> A textbook shortcut says that with a 10% reserve requirement, money equals reserves × 10. In March 2020 the Fed cut the reserve requirement to **zero**. What would the shortcut predict, and did it happen?

> [!check]- Answer & Why  
> The multiplier would be 1 ÷ 0, which has no limit. Banks did not create unlimited money.

**Refute.** The 2008–2014 episode shows reserves rising about 60-fold while broad money rose about half. Some of that rise came directly from the Fed's purchases from non-banks, which created deposits without any bank loan. Japan is a second case: its central bank greatly increased reserves from 2001 to 2006, yet bank lending kept shrinking for most of that period.

**Repair.** Adding reserves does not by itself add capital or create a creditworthy borrower. In normal modern practice, the central bank steers the *price* of reserves, and lending depends on whether loans make sense at the resulting rates.

**Boundary.** Reserve rules can still matter. Some central banks, including China's, actively change reserve requirements, which can affect banks' costs and room to lend. That still does not guarantee a fixed multiple.

#### Misconception 2: "Loans create deposits, so banks can create money without limit"

> [!question] Predict  
> Harbor types a $1 billion deposit for a borrower who will probably never repay. The borrower sends it all to another bank. What goes wrong?

> [!check]- Answer & Why  
> Harbor must find $1 billion of reserves to settle the payment. It is left with an IOU that is probably worthless. When it recognizes the loss, its 12 million of capital is far too small to absorb it.

**Repair.** Typing a deposit is easy. Making a loan that will be repaid, can be funded profitably, and fits within the capital rule is the hard part.

**A related trap: "Banks just lend out savers' deposits."** The loan *creates* a deposit at the moment it is made. Deposits and reserves still matter because payments can leave the bank, but the loan is not a handover of one saver's money.

---

### Contrasting Cases

| Episode | What changed | Main limit | Result |
| --- | --- | --- | --- |
| **Japan, 1990s:** property and share prices collapsed | Loan losses weakened bank capital, and many firms wanted to repay debt | Both tightened; their relative importance is debated | Lending stalled and later shrank |
| **United States, 2022–23:** the Fed raised its policy rate from near zero to above 5% | Typical home loan rates went from about 3% to about 7% | Mainly demand, working through price | New home borrowing fell sharply |
| **Non-example:** a central bank swaps new reserves for government IOUs that banks already own | Reserves rise; capital and creditworthy demand are assumed unchanged | Whichever bound before | No automatic increase in lending |

The non-example *looks* like it should expand lending because reserves rise. In this stripped-down case, neither $D$ nor $K/k$ changes. In real life such purchases can also push down some interest rates, which could raise demand. That would work through $D$, not through a fixed multiplier.

**Diagnostic question:** did the event change borrowers, loan rates, or capital? Then ask which limit is now smaller.

---

### Exit Check (Unassisted Production)

Answer without looking back.

> [!question] 1. Mechanism recall  
> Why can one loan default reduce future lending by much more than the size of the loss, while leaving total deposits unchanged at that moment?

> [!check]- Answer & Why  
> The loss comes out of capital. Because capital must be a fraction of loans, each unit of capital supports several units of lending. With a 10% rule, losing 1 removes 10 of capacity.
>
> Deposits are unchanged because the bank still owes depositors what it owed before. Lending and deposits fall later if the bank must shrink. If it had plenty of spare capital, it might not need to shrink at all.

> [!question] 2. Discrimination  
> Name the binding limit, or explain why you cannot.
>
> - **(a)** A bank has spare capital. Loan rates jump and applications from good borrowers dry up.
> - **(b)** A bank has suffered large losses, is at its minimum capital level, and has a queue of good borrowers.
> - **(c)** A bank's reserves double. You are told nothing else.

> [!check]- Answer & Why
>
> - **(a) Demand.** The bank is allowed to lend more but lacks willing, qualified borrowers.
> - **(b) Capital.** Good borrowers exist, but the rule stops further lending.
> - **(c) Cannot tell.** Reserves reveal neither $D$ nor $K/k$. You need information about borrowers, loan rates, and capital.

> [!question] 3. Novel transfer  
> After a property bust, banks in the invented country of Veltria have total capital of 5 billion and a 10% requirement. Loans are 45 billion. Creditworthy demand is 40 billion at today's 9% loan rate.
>
> The central bank cuts its policy rate, and loan rates fall to 5%. At 5%, creditworthy demand would be 60 billion.
>
> Where was lending heading before the cut, and where is it heading after? What happens to broad money, and what binds?

> [!check]- Answer & Why  
> **Before:** the ceiling is $5 / 0.10 = 50$ billion and demand is 40. Demand binds, so lending heads down from 45 toward 40, shrinking broad money.
>
> **After:** demand is 60 but the ceiling is still 50. Capital binds, so lending can head up toward 50 and no further on current capital. Broad money from lending rises when new loans exceed repayments.
>
> The rate cut works, but only partly. It also **changes which limit binds**. More lending beyond 50 would need more capital. This assumes banks are willing to use all the room; in practice they often keep a cushion above the minimum.

> [!question] 4. Spiral link: tubs and taps  
> Over one year after a rate rise, banks make 90 billion of new loans and receive 100 billion of repayments. A reporter says, "Banks are still lending billions, so they are still adding to the money supply." Evaluate this claim.

> [!check]- Answer & Why  
> It confuses a flow with the change in a stock. New loans are the tap filling the tub, and repayments are the drain. The drain is larger by 10 billion, so bank lending **reduced** broad money by 10 billion that year.
>
> This is the loan-creates-deposit mechanism running alongside its reverse, repayment-destroys-deposit. Other sources could still change total broad money.

---

### Retention Anchors

**Primitives**

- **Bank capital:** assets minus liabilities, the owners' cushion against losses.
- **Capital requirement:** a minimum ratio of capital to assets (here simplified to loans).
- **Creditworthy loan demand:** borrowing that is both wanted and likely enough to be repaid.
- **Policy interest rate:** the short-term rate the central bank uses to steer borrowing costs.

**Causal edges**

- Loan losses → lower capital → lower ceiling → possibly less lending.
- Higher policy rate → higher loan rates → lower creditworthy demand → slower lending.
- Weaker borrower prospects → demand shifts left → slower lending.
- New loans smaller than repayments → broad money from lending falls.

**Refuted**

- ✗ Reserves × a fixed number automatically gives the money supply.
- ✗ Banks can create unlimited money because loans create deposits.
- ✗ Capital and reserves are the same thing.
- ✗ Banks simply pass savers' deposits on to borrowers.

**One-line test:** *Who wants to borrow and can repay, how much does capital allow, and which is smaller?*

## Silicon Valley Bank 2023: Short of Cash or Short of Value?

## Silicon Valley Bank 2023: Short of Cash or Short of Value?

### Advance Organizer

You already know that a deposit is a bank's promise to pay, and that bank capital is its net worth: what it owns minus what it owes. This unit turns those ideas into a diagnosis. When a bank is in trouble, you will ask two separate questions:

1. **Cash:** Can it pay what is being demanded *right now*?
2. **Value:** Is what it owns worth more than what it owes?

The answers determine which rescue tools can work. The case is Silicon Valley Bank (SVB), a large US bank that served technology companies and failed in March 2023.

> [!question] Entry Prediction  
> SVB had put a large share of its money into bonds issued or backed by the US government and its agencies. A bond is a tradable IOU that promises set payments on set dates. Suppose those payments were certain to arrive.
>
> 1. Could SVB still lose money on these bonds?
> 2. If the Federal Reserve (the "Fed", the US central bank) had lent SVB plenty of cash, would that have repaired any loss?
>
> Write down yes or no for each, with one reason.

> [!check]- Answer & Why
>
> 1. **Yes.** A promise of future money has a *price today*. When interest rates rise, that price falls, even if every payment is still going to be made.
> 2. **No.** A loan adds cash and adds an equal debt. Net worth does not move. It can buy time, but it does not fill a hole.
>
> The rest of the unit shows both results with numbers.

### Intuition to Formalism (Concreteness Fading)

#### Three days in March

- **Wednesday 8 March:** SVB announced it had taken a $1.8 billion loss selling securities to get cash, and planned to raise new capital. ("Securities" here means bonds. "Raising capital" means selling new shares to build up net worth.) [federalreserve](https://www.federalreserve.gov/newsevents/testimony/barr20230328a.htm)
- **Thursday 9 March:** Depositors pulled $42 billion in one day. [sites.nd.edu](https://sites.nd.edu/esims/files/2026/11/slides_svb.pdf)
- **Friday 10 March:** Regulators closed the bank. It had expected more than $100 billion of further withdrawals that day. [forvis](https://www.forvis.com/getmedia/42c4931f-b9fe-435f-ad33-4b2452fa2f60/Takeaways-From-Recent-Bank-Failures.pdf)

Most of this money was not leaving as banknotes. Depositors were sending it to other banks, so SVB had to settle those payments with central-bank reserves or other cash it could get immediately.

#### Step 1: The balance sheet as reported

These are rounded figures for SVB's parent company at the end of 2022, published in late February 2023. [icaew](https://www.icaew.com/insights/viewpoints-on-the-news/2023/mar-2023/chart-of-the-week-silicon-valley-bank)

| Owns (assets) | $ billion | Owes, plus net worth | $ billion |
| --- | --- | --- | --- |
| Cash | 14 | Deposits | 173 |
| Bonds it might sell | 26 | Other borrowing and debts | 23 |
| Bonds it planned to keep to the end | 91 |  |  |
| Loans | 74 | **Net worth** | **16** |
| Other | 7 |  |  |
| **Total** | **212** | **Total** | **212** |

On paper, net worth is $212 - 173 - 23 = 16$.

The accounting rules allowed the two bond groups to be recorded differently. The "might sell" group was shown at current market price. The "keep to the end" group, called **held-to-maturity**, was shown at roughly what SVB had paid. (*Maturity* is the date of the final payment.)

#### Step 2: Worked example, why a safe bond loses value

Take a simplified bond that makes one payment after ten years.

**Buy it when the interest rate is 2%.** You pay $100, and it promises:

$$
100 \times 1.02^{10} = 121.90
$$

*Why:* $100 growing at 2\% a year for ten years reaches $121.90.

**Then the rate on new, similar bonds rises to 5%.** A buyer now asks: how much must I invest today at 5% to get $121.90 in ten years?

$$
\text{Price today} = \frac{121.90}{1.05^{10}} = 74.84
$$

*Why:* Nobody will pay $100 for your bond when about $75 buys the same future payment elsewhere.

**Result:** The promise is unchanged, but the sale price has fallen by about 25%. A bond with only one year left would be $102 / 1.05 = 97.14$, a fall of about 3%. **The longer the wait, the bigger the price drop.**

This is what happened to SVB. The Fed had raised its policy rate steeply from March 2022 to fight fast-rising prices, and SVB held many long-dated bonds.

#### Step 3: Reprice the bonds (the value test)

SVB's $91 billion of held-to-maturity bonds had a market value of only $76.2 billion. The gap of about $15 billion is a **paper loss**: a fall in market price that has not yet been turned into cash by selling. [blogs.cfainstitute.org](https://blogs.cfainstitute.org/?p=25144)

| $ billion | As reported | Bonds at market price |
| --- | --- | --- |
| Total assets | 212 | 197 |
| Minus all debts | 196 | 196 |
| **Net worth** | **16** | **about 1** |

A cushion that looked like $16 billion was about $1 billion at market prices. This was visible before the run to anyone who read the accounts closely.

#### Step 4: Count the cash (the cash test)

Demand on 9 March ($42 billion) was three times the cash SVB had reported at the end of 2022 ($14 billion). The expected demand for both days was about 85% of its deposits. [forvis](https://www.forvis.com/getmedia/42c4931f-b9fe-435f-ad33-4b2452fa2f60/Takeaways-From-Recent-Bank-Failures.pdf)

One reason the run was so large: reportedly about 87% of SVB's deposit dollars were uninsured, meaning no government promise covered them if the bank failed. [youngkim.house.gov](https://youngkim.house.gov/?p=1351)

#### The abstract rule

Two terms now have precise meanings:

- **Solvency** is the value test: assets, honestly valued, are at least as large as debts.

$$
\text{Net worth} = \text{Value of assets} - \text{Debts} \geq 0
$$

- **Liquidity** is the cash test: the bank can get enough cash, in time, to meet what is due.

$$
\text{Cash obtainable in time} \geq \text{Payments demanded}
$$

|  | **Passes value test** | **Fails value test** |
| --- | --- | --- |
| **Passes cash test** | Healthy | **Insolvent** but still paying, for now |
| **Fails cash test** | **Illiquid** only | **Both** |

SVB clearly failed the cash test. On value, it was close to zero at market prices even before forced sales and the loss of its depositors.

> [!question] Faded Example: Harbor Bank (hypothetical)  
> Harbor Bank has cash 10, bonds bought for 60 and now worth 48, and loans worth 40. It owes depositors 100. Withdrawals of 25 are demanded today. All figures are in millions.
>
> - **Given:** Reported net worth is $10 + 60 + 40 - 100 = 10$.
> - **Your step A:** Run the value test at market price.
> - **Your step B:** Run the cash test, before any borrowing or selling.
> - **Your step C:** Name the diagnosis.

> [!check]- Answer & Why
>
> - **A:** $10 + 48 + 40 - 100 = -2$. It fails: the 12 paper loss is larger than the 10 cushion.
> - **B:** Cash of 10 is less than the 25 demanded. It fails.
> - **C:** **Both.** It lacks cash and value. Fixing only the cash would still leave a hole of 2.

### First-Principles Mechanism & Misconceptions

#### Why banks are exposed to the cash problem

A bank promises that deposits can leave at once, while many of its assets pay back over years. Even a solvent bank cannot turn all of them into cash quickly at full value.

A rushed sale, often called a **fire sale**, means accepting a lower price to get cash fast. This can turn a cash problem into a value problem.

**Worked example (hypothetical, millions).** Pine Bank has cash 5, bonds worth 50, loans worth 55 and deposits of 100. Net worth is 10. Depositors demand 20, so it needs 15 more cash.

If a rushed sale fetches only 90% of market value, the bonds it must give up, $X$, satisfy:

$$
0.9X = 15 \quad\Rightarrow\quad X = 16.67
$$

It loses 1.67, and net worth falls to 8.33. With a bigger withdrawal or a deeper discount, the whole cushion could disappear. Each depositor then has a reason to leave before the others, which is the logic of a bank run.

#### Tool 1: Lender of last resort

A **lender of last resort** is an institution, usually the central bank, that lends cash to a bank when others will not. The bank pledges **collateral**: assets the lender can keep if the loan is not repaid.

Pine Bank borrows 15 from the central bank instead of selling:

| Millions | Start | After borrowing | After paying 20 |
| --- | --- | --- | --- |
| Cash | 5 | 20 | 0 |
| Bonds and loans | 105 | 105 | 105 |
| Deposits | 100 | 100 | 80 |
| Central-bank loan | 0 | 15 | 15 |
| **Net worth** | **10** | **10** | **10** |

*Why it works:* The loan supplies cash without a rushed sale, so the cushion survives.

*Why it is limited:* Every dollar lent is also a dollar owed. If net worth started at $-2$, it would stay at $-2$.

A classic guideline, associated with the nineteenth-century writer Walter Bagehot, is to lend freely to **solvent** banks, against good collateral, at a higher-than-normal interest rate. In a real panic, telling solvent from insolvent quickly can be very hard.

#### Tool 2: Deposit insurance

**Deposit insurance** is a promise, backed by a fund or government, to repay depositors up to a limit if their bank fails. The standard US limit is $250,000 per depositor, per bank, for each type of account ownership.

*Why it works:* If your money is covered, you gain little by racing to withdraw it.

*What it leaves unchanged:* The bond is still worth less. Insurance decides **who absorbs a loss**, and it can prevent a panic from adding more losses.

#### What happened that weekend

On Sunday 12 March, US authorities used an emergency legal power to protect all depositors at SVB and Signature Bank, a second bank that failed. This covered amounts above the usual limit. The banks still failed, and shareholders lost their investment. [fdic](https://www.fdic.gov/news/speeches/2023/spmar2923.html)

The FDIC, the US deposit insurer, estimated in May 2023 that SVB's failure would cost its insurance fund $16.1 billion. The cost of covering uninsured deposits was to be recovered through an extra charge on banks. [fdic](https://www.fdic.gov/news/speeches/2023/spmay1723.html)

The Fed also opened a new lending program for other banks, letting them borrow against government-backed securities at face value for up to a year. A bond bought at $100 but now priced at $85 could support a $100 loan. That was unusually generous cash support, but the money still had to be repaid. [banking.senate.gov](https://www.banking.senate.gov/download/03/27/2023/barr-testimony-3-28-23&download=1)

#### The causal chain

```mermaid
flowchart TD
    A["Fed raises interest rates"] --> B["Market price of long bonds falls"]
    B --> C["Value cushion shrinks: a solvency problem"]
    C --> D["Loss on sale and plan to raise capital announced"]
    D --> E["Uninsured depositors run"]
    E --> F["Cash demanded exceeds cash available: a liquidity problem"]
    F --> G["Rushed sales would lock in more losses"]
    G --> C
    H["Lender of last resort"] -. "supplies cash" .-> F
    I["Deposit guarantee"] -. "weakens reason to run" .-> E
```

Neither dotted arrow points to the fall in bond prices. These tools act on cash and on behaviour.

#### Misconception 1: "Safe government bonds mean a bank cannot lose money"

> [!question] Predict  
> A bank buys a government bond for $100 million. The government never misses a payment. Interest rates rise, and the bank must sell the bond next week. Can it get less than $100 million?

> [!check]- Answer & Why  
> **Yes.** **Refute:** "Safe" here means the issuer is very unlikely to default. It does not mean the price today is fixed.
>
> **Repair:** Separate two risks. *Default risk* asks whether the payments will arrive. *Interest-rate risk* asks what those future payments will sell for now. SVB's problem with these bonds was the second.

#### Misconception 2: "Emergency central-bank lending makes an insolvent bank solvent"

> [!question] Predict  
> A bank has assets worth 95 and debts of 100. The central bank lends it 30 in cash. What is its net worth now?

> [!check]- Answer & Why  
> **Still $-5$.** Assets become $95 + 30 = 125$ and debts become $100 + 30 = 130$.
>
> **Refute:** More cash is not more net worth, because the cash came with an equal debt.
>
> **Repair:** Lending fixes timing. A value hole needs a gain in asset value, new money from shareholders that need not be repaid, a transfer from someone else, or losses imposed on those the bank owes.

#### Boundaries of the rule

- **A paper loss can reverse.** If rates fall, bond prices rise. A bond paid in full also returns its promised amount at maturity. Waiting still has a cost, because the bank may have to pay more to keep depositors than the old bond earns.
- **Loan terms matter.** A loan at an unusually cheap rate gives the bank a benefit that can raise its value over time. This is a subsidy, distinct from the cash itself.
- **Valuing a live bank is harder than the table suggests.** Loyal depositors who accept low interest are valuable to a bank, though this value is largely absent from its balance sheet. It disappears if they leave. So whether SVB was insolvent *before* the run depends partly on how much you think that loyalty was worth.

### Contrasting Cases

**Northern Rock, 2007, revisited.** This British mortgage lender relied heavily on borrowing from financial firms. When that funding dried up, it could not easily roll it over (replace old borrowing with new). News that it had sought Bank of England support was followed by depositor queues. The government then guaranteed its deposits, and the bank was later taken into public ownership.

| Case | What started it | Cash test | Value test | What a tool can do |
| --- | --- | --- | --- | --- |
| Northern Rock (2007) | Funding could not be renewed | Failed | Mainly judged solvent at first; this later became much more doubtful | Loan supplies cash; guarantee calms depositors |
| SVB (2023) | Rate rises hit long bonds; uninsured depositors ran | Failed | Near zero at market prices, before further damage | Loan alone buys time but leaves the hole |
| Bank with bad loans and calm, insured depositors (hypothetical) | Borrowers default | Passes for now | Fails | Needs losses dealt with, even with no queue |
| **Non-example:** bank with a small bond paper loss, a large cushion and ample cash (hypothetical) | Rates rise | Passes | Passes | No rescue needed |

The non-example matters: **a paper loss alone is not failure**. Compare its size with net worth, then check whether the bank can be forced to get cash quickly.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain in two or three sentences how a rise in interest rates could help bring down a bank whose bonds never default.

> [!check]- Answer & Why  
> Higher rates lower today's price of the bond's fixed future payments, which shrinks net worth at market value. Depositors who worry about this withdraw. The bank may then have to sell at those lower prices, turning paper losses into realised ones while running short of cash.
>
> A complete answer links **price, net worth, withdrawals and forced sales**.

> [!question] 2. Discrimination  
> Classify each hypothetical bank. Figures are asset value, debts, available cash and cash due today.
>
| Bank | Assets | Debts | Cash | Due |
| --- | --- | --- | --- | --- |
| A | 120 | 100 | 5 | 20 |
| B | 90 | 100 | 30 | 10 |
| C | 92 | 100 | 4 | 25 |

> [!check]- Answer & Why
>
> - **A: illiquid only.** It has net worth of 20 but is 15 short of cash. Lending against good collateral suits this case.
> - **B: insolvent but currently liquid.** It can pay today, yet it is 10 short of covering all its debts.
> - **C: both.** It is 21 short of cash and has net worth of $-8$. A loan could close the cash gap but not the value gap.

> [!question] 3. Novel transfer  
> Meadow Bank (hypothetical) has cash 8, bonds with a market value of 44, loans worth 62 and deposits of 108. Of those deposits, 90 are insured and 18 are not. Uninsured depositors want 14 today.
>
> (a) Diagnose it and say which tool helps.  
> (b) Rates then jump again and the bonds fall to 36. Starting from the original balance sheet, what changes?

> [!check]- Answer & Why  
> **(a)** Net worth is $8 + 44 + 62 - 108 = 6$, so it is solvent. It is 6 short of cash. A central-bank loan of at least 6 against its bonds or loans can cover the gap without a rushed sale. Deposit insurance helps keep the 90 from running but gives no guarantee to the uninsured 18.
>
> **(b)** Net worth is $8 + 36 + 62 - 108 = -2$, so it now fails both tests. A loan can still pay the 14 but leaves the hole of 2. Someone must supply new net worth or bear the loss. Guaranteeing the uninsured deposits could stop their run, but the guarantor would be exposed to the shortfall.

> [!question] 4. Spiral link: what was in the account?  
> In the Northern Rock queues, was each person's deposit sitting in the bank as cash with their name on it? Use your answer to explain why both queues in 2007 and online transfers in 2023 could overwhelm a bank.

> [!check]- Answer & Why  
> **No.** A deposit is the bank's promise to pay. The bank holds much less immediately available cash than it has promised. Withdrawing banknotes uses its cash, and transferring to another bank requires settlement, usually in reserves.
>
> The method of leaving differs, but the problem is the same: many promises are called at once. Online transfers can make this much faster.

### Retention Anchors

**Primitives**

- **Liquidity:** enough cash, in time.
- **Solvency:** assets worth at least as much as debts.
- **Lender of last resort:** lends cash against collateral when others will not.
- **Deposit insurance:** promises repayment of covered deposits if a bank fails.

**Causal edges**

- Rates rise → prices of existing fixed-payment bonds fall → market net worth falls.
- Doubt → withdrawals → cash shortage → rushed sales → larger losses.
- Central-bank loan → more cash and equally more debt → no immediate change in net worth.
- Deposit guarantee → less reason to run → asset losses still have to be borne.

**Refuted misconceptions**

- "No default risk" does **not** mean "no risk of loss".
- "Rescued with cash" does **not** mean "made solvent".

**Diagnostic habit:** First value the assets. Then count the cash. Then ask who is able, and likely, to leave.

## Chapter 1 Synthesis: Where Money Comes From

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    RATE["Policy interest rate rises"] -->|"dearer loans"| DEM["Creditworthy loan demand falls"]
    DEM -->|"slows"| LEND["Bank lending"]
    CAP["Bank capital"] -->|"limits"| LEND
    LEND --> DEP["New deposit: broad money rises"]
    REPAY["Principal repaid"] --> SHRINK["Loan and deposit shrink: broad money falls"]
    DEP --> PAY["Payment to another bank"]
    PAY -->|"deposit leaves"| RES["Reserves leave too"]
    RES -->|"if outflows exceed available cash"| SHORT["Liquidity shortage"]
    RATE -->|"old fixed-payment bonds lose value"| LOSS["Asset losses"]
    DEF["Borrowers default"] --> LOSS
    LOSS --> LOWCAP["Net worth falls"]
    LOWCAP --> CAP
    LOWCAP --> DOUBT["Depositors doubt the bank"]
    DOUBT --> RUN["Bank run"]
    RUN --> SHORT
    SHORT --> SALE["Rushed asset sales"]
    SALE --> LOSS
    LOLR["Lender of last resort"] -.->|"lends cash against collateral"| SHORT
    INS["Deposit insurance"] -.->|"reduces the reason to run"| RUN
```

**The chapter in one line:** lending creates money, payments test a bank's cash, and losses test its capital.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking... | Use the second when asking... | Failure mode |
| --- | --- | --- | --- |
| **Liquidity vs. solvency** | Can the bank pay *now*? | Are its assets worth at least its debts? | Thinking an emergency loan repairs losses |
| **Reserves vs. capital** | What can the bank use to settle payments? (an asset) | How large a loss can the owners absorb? (assets minus liabilities) | Calling capital a pile of cash |
| **Deposits vs. reserves** | What can households and firms spend? | What do banks use to pay each other? | Saying banks lend reserves to households |
| **Lending vs. paying** | Was a new deposit created? | Did an existing deposit change owner? | Counting each transfer as new money |
| **Repayment vs. default** | Was principal paid, cancelling loan and deposit? | Was the loan lost, reducing the bank's net worth? | Saying default destroys the deposit the borrower already spent |
| **Demand limit vs. capital limit** | Do people who can repay want to borrow? | Does the bank have enough cushion to lend more? | Assuming spare capital guarantees new loans |
| **Lender of last resort vs. deposit insurance** | Who supplies cash to the *bank*? | Who protects covered *depositors* if it fails? | Treating either one as erasing asset losses |

### Interleaved Practice Set

> [!question] 1. Room to lend, but enough to pay?  
> A bank has reserves of 20, loans of 180, deposits of 180 and capital of 20. Its capital must be at least 10% of loans.
>
> It lends Carmen 15, and she pays all of it to a supplier at another bank. Another customer then repays 5 of principal from a deposit at this bank.
>
> 1. What does the bank's balance sheet look like now?
> 2. What happened to broad money across the whole economy?
> 3. Could it now lend another 10 that will also be paid to another bank?

> [!check]- Answer & Why
>
> 1. Reserves are **5**, loans **190**, deposits **175** and capital **20**. Assets of 195 equal deposits plus capital of 195.
> 2. Broad money rose by **10**: the loan added 15 and the repayment removed 5. The payment only moved money between banks.
> 3. **Capital allows it, but it needs more reserves.** Loans would be 200, and 20 ÷ 200 is exactly 10%. The payment needs 10 in reserves and the bank has 5, so it must obtain at least 5 more, for example by borrowing or attracting deposits.

> [!question] 2. Two queues, two diagnoses  
> Depositors want to withdraw 20 from each bank. Asset values shown are current values.
>
|  | Reserves | Other assets | Deposits | Capital |
| --- | --- | --- | --- | --- |
| Bank X | 10 | Bonds: 70 | 85 | −5 |
| Bank Y | 5 | Loans: 95 | 90 | 10 |
>
> The central bank lends each exactly what it lacks. Which bank's problem is solved?

> [!check]- Answer & Why  
> X borrows 10 and Y borrows 15. Both can now pay the 20.
>
> Afterwards, X has bonds of 70 against debts of 75 (65 deposits and 10 to the central bank), so its capital is **still −5**. Y has loans of 95 against debts of 85 (70 deposits and 15 to the central bank), so its capital is **still 10**.
>
> Y had a liquidity problem, which the loan can bridge. X is also insolvent: someone must put in new capital or bear the loss. A central-bank loan adds cash and debt in equal amounts.

> [!question] 3. "Plenty of reserves, so lending will boom"  
> Before a policy rate rise, monthly new loans are 60 and principal repayments are 50. Afterwards, new loans are 40 and repayments are still 50. Banks hold ample reserves throughout.
>
> What happened to broad money from lending? Does this show that banks ran short of reserves or capital?

> [!check]- Answer & Why  
> It changed from **+10 a month to −10 a month**. Broad money from lending is now shrinking.
>
> The figures do not show a shortage of either. A likely explanation is that dearer loans reduced creditworthy demand. To test it, look at loan applications, rejection rates and banks' capital ratios. Ample reserves do not make anyone want to borrow.
>
> Other events can also change total broad money, so this calculation covers only the lending channel.

> [!question] 4. Follow one loan to a bad end  
> All accounts are at one bank. For each event, give the change in broad money and in the bank's capital.
>
> 1. Jun borrows 1,000 and pays it to Ana.
> 2. Ana withdraws 200 in cash.
> 3. Jun pays 50 interest from his wage deposit.
> 4. Jun repays 300 of principal from his wage deposit.
> 5. Jun defaults on the remaining 700, and nothing is recovered.

> [!check]- Answer & Why
>
| Event | Broad money | Bank capital | Why |
| --- | --- | --- | --- |
| 1. Loan and payment | +1,000 | 0 | Lending creates the deposit; paying Ana moves it |
| 2. Cash withdrawal | 0 | 0 | A deposit is swapped for cash |
| 3. Interest | −50 | +50 | The bank owes less in deposits |
| 4. Principal | −300 | 0 | Loan and deposit shrink together |
| 5. Default | 0 | −700 | The loan asset is lost; other people keep their money |
>
> The totals are **+650** for broad money and **−650** for capital. This assumes the bank has not yet paid the interest back out as wages or other spending. Event 2 also drains 200 of the bank's cash, even though broad money is unchanged.

### Novel Transfer Challenge

> [!question] The wallet that is "as safe as government bonds"  
> A company that is not a bank runs a phone wallet. Customers transfer 100 from their bank deposits and receive 100 tokens, each redeemable for 1 on demand. The owners add 5. The company keeps 15 in a bank deposit and buys 90 of long-term government bonds from households. It has no deposit insurance and cannot borrow from the central bank.
>
> Interest rates rise and the bonds' market value falls by 10%. Holders ask to redeem 30 tokens. Assume bonds can be sold at market value.
>
> 1. Using this chapter's definition of broad money, did issuing the tokens increase it?
> 2. Is the company solvent?
> 3. Can it pay the 30?
> 4. Why might the other holders now rush to redeem?
> 5. Would a loan of 15 fix the problem?

> [!check]- Answer & Why
>
> 1. **No.** Tokens are neither cash nor bank deposits. The customers' deposits passed to the company, and most then passed to the bond sellers.
> 2. **No.** Bonds worth 81 plus a deposit of 15 make 96, against 100 owed. Net worth is **−4**, even if the government never defaults.
> 3. **Yes.** It uses the 15 deposit and sells 15 of bonds.
> 4. That leaves **66 of assets backing 70 tokens**, about 0.94 each. Early holders received 1 each, but not everyone left can. Leaving first pays, and rushed sales at a discount would make the gap larger.
> 5. **No.** A loan could delay bond sales, but it adds equal cash and debt, leaving net worth at −4. The owners would need to add at least 4 to cover the gap, and more to rebuild a cushion.
>
> **Why it transfers:** the company is not a bank and its tokens are not deposit money in our definition, yet it can still suffer a run. The warning sign is an immediate promise backed by assets whose value can fall.


# Spending, Income, and the Business Cycle

## 2008–09: When Lending Stalls and Spending Falls

## 2008–09: When Lending Stalls and Spending Falls

### Advance Organizer

**Where you are.** Chapter 1 explained how banks create money by lending. This unit follows what happens to spending and jobs when that lending pulls back.

**One-line refresher.** Banks cannot lend without limit: they need enough capital (their own net worth), creditworthy people who want to borrow, and loans that pay more than the funding costs, which the policy interest rate influences.

**The puzzle.** How can unpaid home loans cost a job at a business that never made or took one?

**By the end** you can narrate that chain unaided and calculate an unemployment rate. The three new terms are **credit crunch**, **recession** and **unemployment rate**.

> [!question] Entry Prediction  
> A bank has made $100 of loans and has $8 of capital. It must keep capital equal to at least 8% of its loans. Borrowers fail to repay $4. No depositor withdraws anything.
>
> How much must lending shrink if the bank cannot get new capital? **(a)** Not at all, **(b)** about $4, or **(c)** far more than $4. Commit to one and say why.

> [!check]- Answer & Why  
> **(c).** The $4 loss halves the bank's capital, and $4 of capital supports only $50 of loans at 8%. The deposits being there does not help, because the binding limit is capital. The full calculation appears in the practice section.

---

### Concrete-to-Abstract Model

#### Start with one house

US home prices more than doubled between 1998 and 2006. They then fell about 30% on average from mid-2006 to mid-2009. [federalreservehistory](https://www.federalreservehistory.org/essays/great-recession-and-its-aftermath?mod=article_inline)[federalreservehistory](https://www.federalreservehistory.org/-/media/Project/FedHistory/FedHistory/Documents/essaysPDFs/The-Great-Recession-_-Federal-Reserve-History.pdf)

A **mortgage** is a loan to buy a house, with the house as **collateral** (something the lender can take if you stop paying). Consider an illustrative family:

|  | At purchase | After a 30% price fall |
| --- | --- | --- |
| House value | $300,000 | $210,000 |
| Mortgage owed | $285,000 | $285,000 |
| Family's net worth in the house | +$15,000 | −$75,000 |

While prices rose, a family struggling to pay could sell, or replace the old loan with a new one, and clear the debt. After the fall, neither exit works well. If the family defaults, the house no longer covers the loan.

Multiply this across many households. Lenders lose on the mortgages, and so do holders of **mortgage-backed securities** (assets whose payments come from bundles of home loans).

#### Short of cash or short of value?

Recall Silicon Valley Bank. Its bonds lost value as interest rates rose, and depositors then ran. The 2008 crisis also combined the two problems, with a different source of loss:

- **Short of value:** mortgage-linked assets were worth less because borrowers were not paying.
- **Short of cash:** firms relying on short-term borrowing found lenders unwilling to renew it, partly because no one could tell who held the worst losses.

In September 2008 Lehman Brothers, a large Wall Street firm, filed for bankruptcy, and strain turned into panic. [exploros](https://www.exploros.com/summary/case-study:-the-great-recession-4)

#### Losses become a credit crunch

A **credit crunch** is a sharp pull-back in lending: borrowers who would have been approved before are now refused, offered less, or charged much more over the lender's own funding cost.

In October 2008, about 85% of surveyed US banks reported tightening their standards for business loans. "Standards" are the tests a borrower must pass. [federalreserve](https://www.federalreserve.gov/boarddocs/SnloanSurvey/200811/fullreport.pdf)

By December, the US central bank had cut its policy rate target to between 0 and 0.25%. A very low policy rate did not rebuild lost capital or make doubtful borrowers safe. [exploros](https://www.exploros.com/summary/case-study:-the-great-recession-4)

#### Tighter credit reaches jobs

Picture a kitchen-cabinet maker (illustrative). It borrows to buy wood and pay wages, then repays when customers pay.

1. Its bank will not renew the loan on the old terms, so the firm has less cash to operate.
2. Its customers order less. Some cannot borrow to remodel, and others feel poorer because their home's value fell.
3. Selling less and short of cash, the firm stops hiring and lays workers off.
4. Some of those workers miss their own loan payments, which adds to lenders' losses.

Notice that spending fell through **two routes**: less available credit, and households and firms choosing to borrow and spend less. In a survey reported in January 2009, about 60% of US banks, on net, saw weaker demand for business loans. ("On net" means the share reporting weaker demand minus the share reporting stronger.) [federalreserve](https://www.federalreserve.gov/boarddocs/snloansurvey/200902/default.htm)

```mermaid
flowchart TD
    A["House prices fall"] --> B["Borrowers default and houses cover less"]
    B --> C["Lenders lose capital"]
    C --> D["Credit crunch"]
    R["Short-term funding dries up"] --> D
    A --> H["Household net worth falls"]
    D --> E["Households and firms spend less"]
    H --> E
    E --> F["Firms sell and produce less"]
    F --> G["Less hiring and more layoffs"]
    G -->|"more missed payments"| B
```

**The invariant:** a loss on *past* loans can restrict *new* loans, and spending that depended on those loans then falls. The arrow back to defaults is why the damage can feed itself.

#### Naming the damage

A **recession** is a significant fall in economic activity (spending, production, jobs) that spreads across much of the economy and lasts more than a few months. This US recession ran from December 2007 to June 2009. It began before Lehman failed, so Lehman intensified a downturn already under way. [federalreservehistory](https://www.federalreservehistory.org/-/media/Project/FedHistory/FedHistory/Documents/essaysPDFs/The-Great-Recession-_-Federal-Reserve-History.pdf)

To measure the job damage, sort adults into three groups:

- **Employed:** has a job.
- **Unemployed:** has no job, is available to work, and has recently looked for one.
- **Outside the labor force:** neither of these, such as many retirees and full-time students.

The **labor force** is the employed plus the unemployed. The **unemployment rate** is:

$$
\text{Unemployment rate}=\frac{\text{Unemployed}}{\text{Employed}+\text{Unemployed}}\times 100\%
$$

---

### Worked → Faded Practice + Misconception Repair

#### Worked example 1: how a small loss shrinks lending

This toy bank uses one flat 8% requirement. Real capital rules also weigh assets by how risky they are.

|  | Before | Right after the $4 loss |
| --- | --- | --- |
| Loans (asset) | $100 | $96 |
| Deposits and other borrowing (liability) | $92 | $92 |
| Capital (net worth) | $8 | $4 |
| Capital as a share of loans | 8% | about 4.2% |

**Step 1: put the loss on capital.** The bank still owes depositors and lenders $92, so the owners' stake absorbs the loss.

**Step 2: test the requirement.** $4/96 \approx 4.2\%$, which is below 8%.

**Step 3: find the largest permitted loan book, $L$.** Solve $0.08L = 4$, so $L = 50$.

**Step 4: find the gap.** Lending must fall from $96 to $50, a cut of $46.

**Why this matters:** the bank gets there by refusing new loans and not renewing old ones. Loans repaid and not replaced also destroy deposit money. This repairs a common picture: banks do not simply pass a pile of deposits on to borrowers. Here the $92 of funding has not moved, yet the bank cannot keep its lending up.

Real banks can also retain profits or raise new capital, and in 2008–09 many received government capital. These soften the cut.

> [!question] Faded step 1  
> A bank has $200 of loans, $20 of capital and a 10% requirement. It loses $5. You are given that loans are now $195 and capital is $15. With no new capital, how much must lending shrink?

> [!check]- Answer & Why  
> The largest permitted loan book solves $0.10L = 15$, so $L = 150$. Lending must shrink by $195 - 150 = 45$, or **$45**.
>
> Each $1 of capital supports $10 of loans here, so losing $5 removes $50 of capacity: $5 of loans already lost and $45 still to cut.

#### Worked example 2: the unemployment rate

These are rounded US figures as first reported. Unemployment was 7.7 million in December 2007 and 15.7 million in October 2009. [bls](https://www.bls.gov/news.release/archives/empsit_01082010.htm)[bls](https://www.bls.gov/news.release/archives/empsit_11062009.htm)

|  | December 2007 | October 2009 |
| --- | --- | --- |
| Employed | 146.2 million | 138.3 million |
| Unemployed | 7.7 million | 15.7 million |
| Labor force (add the two) | 153.9 million | 154.0 million |
| Unemployment rate (unemployed ÷ labor force) | 5.0% | 10.2% |

The denominator is the labor force, not the whole population, because the rate asks what share of people working or seeking work lack a job. Later data revisions put the peak at about 10%.

> [!question] Faded step 2  
> A town has 9,200 employed, 800 unemployed and 5,000 adults outside the labor force.
>
> 1. Find the unemployment rate.
> 2. Then 200 unemployed people give up searching. No jobs are created. Find the new rate.

> [!check]- Answer & Why
>
> 1. $800/(9{,}200+800) = 8\%$. The 5,000 outside the labor force are excluded.
> 2. $600/(9{,}200+600) \approx 6.1\%$.
>
> The rate **fell while no one found a job**, because people who stop looking leave both the top and the bottom of the fraction. Always check the employment count alongside the rate.

#### Misconception repair

**"A banking crisis stays inside the financial system."** Banks supply credit that other people use to operate and buy. When it tightens, a cabinet maker with no mortgage investments can lose both its loan and its customers. By late 2009, job losses were heavy in construction, manufacturing, and retail. The damage also crossed borders: world goods trade fell by roughly 12% in volume in 2009, as exporters far from any US mortgage lost orders. Tighter trade finance contributed, but weaker demand for goods was important too. [bls](https://www.bls.gov/news.release/archives/empsit_11062009.htm)

**"Recessions happen mainly because people become less willing to work."** The 2007–09 evidence points the other way:

- There were 1.8 unemployed people per job opening when the recession began and 5.8 when it ended. [bls](https://www.bls.gov/opub/mlr/2011/02/art4full.pdf)
- In 2009, openings and hiring hit record lows while layoffs hit record highs. [bls](https://www.bls.gov/opub/mlr/2010/05/art3full.pdf)
- Voluntary quitting fell. A wave of unwillingness to work would be expected to raise it.

Individual choices about working do matter for some unemployment. They do not explain this sudden rise, in which far more people were competing for fewer openings.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the chain  
> Without looking back, explain how falling house prices could cost the job of a truck driver who rents her home and has no debts. Give the cause at every link.

> [!check]- Answer & Why  
> House prices fall, so some borrowers default and their houses no longer cover what they owe. Lenders lose capital and may also lose their short-term funding. They tighten credit. Households and firms borrow and spend less, partly because credit is harder to get and partly because they feel poorer. Fewer goods are bought, so fewer need hauling. The trucking firm cuts drivers.
>
> Her own debts are irrelevant: her job depends on customers who are affected.

> [!question] 2. New case  
> In an invented country, office-building prices crash. Banks had lent heavily to office developers. The central bank cuts its policy rate, but banks still raise their loan standards.
>
|  | Before | After |
| --- | --- | --- |
| Employed | 4,750,000 | 4,500,000 |
| Unemployed | 250,000 | 450,000 |
>
> In addition, 50,000 people who lost jobs have stopped looking.
>
> (a) Why might lending stay tight despite the rate cut?  
> (b) Calculate both unemployment rates.  
> (c) What would help you tell a credit crunch from weak demand for loans?

> [!check]- Answer & Why  
> **(a)** Losses on developer loans have reduced bank capital, and borrowers look riskier. A lower policy rate can cheapen funding but does not by itself repair either problem.
>
> **(b)** Before: $250/5{,}000 = 5.0\%$. After: $450/4{,}950 \approx 9.1\%$. The 50,000 who stopped looking are outside the labor force. Had they kept searching, the rate would be $500/5{,}000 = 10\%$.
>
> **(c)** Higher standards, more refusals and wider markups over funding costs for similar borrowers point to reduced **supply** of credit. Fewer applications from qualified borrowers point to weak **demand**. Both can occur together, so a fall in total lending alone cannot separate them.

---

### Retention Anchors

**Core terms**

- **Credit crunch:** lenders sharply restrict credit or make it much costlier.
- **Recession:** a significant, widespread and lasting fall in economic activity.
- **Unemployment rate:** unemployed ÷ (employed + unemployed).

**Causal chain**

- House prices fall → defaults and losses → less capital and funding → tighter credit → less spending → fewer jobs → possibly more defaults.

**Boundary conditions**

- A price fall need not cause a crisis. The damage depends on how much was borrowed against the asset, who bears the losses, and how much capital and stable funding they have.
- Falling loan totals do not prove a credit crunch, because demand for loans may have fallen.
- The unemployment rate misses people who stopped looking, and it counts part-time workers who want more hours as employed.

## Spending Is Income: Building GDP from Transactions

## Spending Is Income: Building GDP from Transactions

### Advance Organizer

|  |  |
| --- | --- |
| **Position** | Chapter 2/9 (Spending, Income, and the Business Cycle), Unit 14/54 |
| **Behind you** | In 2008–09, lending stalled and spending fell |
| **This unit** | The measuring instrument: what "the economy's spending" and "the economy's income" count |
| **Problem solved** | Given any payment, decide whether it belongs in the total, and where |

**Refreshers**

- **Real and nominal values:** a nominal value is stated in the money of its own time, while a real value removes the effect of price changes. All figures here are nominal.
- **Two sides of every claim:** each transaction has two parties whose records must match.

**Scope:** we use a **closed economy**, one that does not trade with other countries. Cross-border trade is added later.

> [!question] Entry Prediction  
> In one year, four payments happen:
>
> 1. A family buys a five-year-old house for ₱3,000,000.
> 2. The same family pays a real-estate agent ₱90,000 for arranging it.
> 3. The government pays a retiree a ₱10,000 pension.
> 4. The government pays a public nurse ₱30,000 in salary.
>
> How much do these add to the economy's total output for the year? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **₱120,000**: the agent's ₱90,000 plus the nurse's ₱30,000.
>
> The house was produced five years ago, so its sale only changes who owns it. The agent's work and the nurse's work are services produced this year. The pension is money handed over with no new good or service given in return.

### Concrete-to-Abstract Model

#### The case: what shrank in 2009?

In 2009, US gross domestic product, measured in that year's dollars, fell by about 2%, the first full-year fall since 1949. To read that sentence, you need to know what was being added up. A three-business economy shows it.

A farm grows wheat, a mill turns it into flour, and a bakery turns the flour into bread for households.

| Sale | Payer records | Receiver records | What was bought |
| --- | --- | --- | --- |
| Farm → Mill | Mill pays ₱30 | Farm receives ₱30 | Wheat |
| Mill → Bakery | Bakery pays ₱50 | Mill receives ₱50 | Flour |
| Bakery → Households | Households pay ₱90 | Bakery receives ₱90 | Bread |

Adding all three sales gives ₱170. That overstates what was produced, because the wheat is inside the flour and the flour is inside the bread.

- An **intermediate good** is used up in making another good for sale (wheat, flour).
- A **final good or service** is not used up that way (the bread households buy).
- **Value added** is a business's output minus the intermediate goods it bought from others.

#### Follow each peso to a person

Assume no taxes and no wearing out of equipment. Each business pays workers (wages), property owners (rent) and lenders (interest). Whatever is left belongs to the owners (**profit**).

| Business | Output | Bought inputs | Value added | Wages | Rent | Interest | Profit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Farm | ₱30 | ₱0 | ₱30 | ₱20 | ₱4 | ₱0 | ₱6 |
| Mill | ₱50 | ₱30 | ₱20 | ₱12 | ₱0 | ₱3 | ₱5 |
| Bakery | ₱90 | ₱50 | ₱40 | ₱25 | ₱5 | ₱0 | ₱10 |
| **Total** | ₱170 | ₱80 | **₱90** | ₱57 | ₱9 | ₱3 | ₱21 |

Three different routes reach the same number:

- Spending on the final good: **₱90**
- Value added across businesses: ₱30 + ₱20 + ₱40 = **₱90**
- Incomes received: ₱57 + ₱9 + ₱3 + ₱21 = **₱90**

```mermaid
flowchart LR
    H["Households"] -->|"₱90 for bread"| B["Bakery"]
    B -->|"₱50 for flour"| M["Mill"]
    M -->|"₱30 for wheat"| F["Farm"]
    B -->|"₱40 wages, rent, profit"| Y["Incomes: ₱90"]
    M -->|"₱20 wages, interest, profit"| Y
    F -->|"₱30 wages, rent, profit"| Y
    Y -.->|"received by people in households"| H
```

#### The invariant

**Gross domestic product (GDP)** is the market value of all final goods and services newly produced within an economy during a given period.

| Phrase | Test it applies |
| --- | --- |
| **Market value** | Add different things using their prices |
| **Final** | Do not count intermediate goods a second time |
| **Newly produced** | Exclude resales of things made earlier |
| **Within an economy** | **Domestic** means produced inside its borders |
| **During a given period** | GDP is a **flow**, such as pesos per year, not a stock |

"Gross" means that no deduction is made for equipment and buildings wearing out.

The **spending–income identity** says that spending on final output equals the income generated by producing it. An **identity** is true because of how the terms are defined and recorded. It holds in every period, good or bad.

The causal chain behind the bookkeeping is short: every peso paid for final output is received by a business; that business passes some to suppliers and input owners; profit is whatever remains. Suppliers split their receipts the same way. Because profit is the remainder, nothing is left unassigned, even when profit is negative.

#### Sorting the spending side

Economists label total GDP $Y$ and divide the spending on it by purpose and buyer:

$$
Y = C + I + G
$$

| Component | Includes | Does not include |
| --- | --- | --- |
| **Consumption** ($C$) | Household purchases of new goods and services: food, haircuts, phones, rent | New homes |
| **Investment** ($I$) | New machines, business buildings and new homes; additions to **inventories** (unsold goods and materials held by firms) | Buying shares or other financial assets |
| **Government purchases** ($G$) | New goods and services obtained by government: road construction, school supplies, public employees' work | Pensions, cash aid, interest on government debt |

In everyday speech, buying shares is "investing". In GDP accounting, **investment** means adding to the economy's equipment, buildings, homes or inventories.

Payments made with nothing newly produced given in return, such as pensions and cash aid, are called **transfer payments**.

```mermaid
flowchart TD
    A["A payment, or goods added to stock"] --> B{"New good or service produced?"}
    B -- "No" --> X["Not in GDP"]
    B -- "Yes" --> C{"Used up making another good for sale?"}
    C -- "Yes" --> N["Intermediate: not counted separately"]
    C -- "No" --> D{"Who gets it or holds it?"}
    D -- "Government" --> G["G"]
    D -- "Firm, or buyer of a new home" --> I["I"]
    D -- "Household, not a new home" --> CC["C"]
```

#### Back to 2008–09

Suppose households that cannot borrow, or are afraid to, postpone buying new cars.

1. Cars already built but not sold pile up. They count as inventory investment, so this output is still in GDP.
2. Carmakers then cut production.
3. The cars not built generate no wages for assembly workers, no sales for parts suppliers and no profit for owners. Spending and income are lower by the same total.

Now connect this to stocks and flows. A fall in the price of **existing** houses reduces owners' net worth, which is a stock. It is not itself a subtraction from GDP, which is a flow. It can still matter indirectly if people who feel poorer, or who can borrow less, buy less newly produced output.

### Worked → Faded Practice + Misconception Repair

#### Worked example: sort a year of transactions

| Transaction | Component | Counted | Causal rationale |
| --- | --- | --- | --- |
| Households buy groceries and haircuts, ₱500 | $C$ | ₱500 | New final goods and services |
| Households buy new bicycles, ₱160 | $C$ | ₱160 | New final goods |
| The bicycle maker also built ₱40 of bicycles that remain unsold | $I$ | ₱40 | Produced this year and added to inventory |
| A family buys a home built this year, ₱1,000 | $I$ | ₱1,000 | New homes are investment |
| The family sells its old home, ₱700 | None | ₱0 | Ownership of past output changes |
| It pays the agent on that sale, ₱20 | $I$ | ₱20 | A new service; national accounts treat home-transfer costs as investment |
| A bakery buys a new oven, ₱90 | $I$ | ₱90 | New equipment that lasts beyond the period |
| The bakery buys flour and uses it up, ₱40 | None separately | ₱0 | Its value is already in the bread households buy |
| Government pays public teachers, ₱150 | $G$ | ₱150 | Teaching is a service produced this year |
| Government pays for a new road, ₱80 | $G$ | ₱80 | New output obtained by government |
| Government pays pensions, ₱60 | None | ₱0 | A transfer payment |
| A bank lends a household ₱300 | None | ₱0 | A loan and a deposit are created, but no good or service |

**Step 1.** $C = 500 + 160 = 660$

**Step 2.** $I = 40 + 1000 + 20 + 90 = 1150$

**Step 3.** $G = 150 + 80 = 230$

**Step 4.** $Y = 660 + 1150 + 230 = 2040$

GDP is **₱2,040**, and the identity says this production generated ₱2,040 of income.

#### Faded practice: complete both sides

In one year:

- A logger harvests timber and sells it to a carpenter for ₱100. The logger pays ₱70 in wages and keeps ₱30 as profit.
- The carpenter uses all the timber to make tables worth ₱300. Households buy ₱250 of them, and ₱50 remain unsold.
- The carpenter pays ₱120 in wages and ₱30 in rent.
- The government pays a police officer ₱80 and gives families ₱40 in cash aid.

> [!question] Fill the blanks
>
> - $C =$ ___, $I =$ ___, $G =$ ___, so $Y =$ ___
> - Carpenter's value added = ___
> - Carpenter's profit = ___
> - Total income = logger (₱70 + ₱30) + carpenter (___) + officer (___) = ___

> [!check]- Answer & Why
>
> - $C = 250$, $I = 50$, $G = 80$, so $Y = 380$. The unsold tables are inventory investment. The cash aid is a transfer.
> - Carpenter's value added: $300 - 100 = 200$. The timber is an intermediate good.
> - Carpenter's profit: $300 - 100 - 120 - 30 = 50$.
> - Total income: $(70 + 30) + (120 + 30 + 50) + 80 = 380$.
>
> The carpenter's profit counts the ₱50 of unsold tables as output the business now owns. Cash received from table sales (₱250) only covers timber, wages and rent. Recorded income includes the value produced, whether or not it has been turned into cash.

#### Misconception repair

**"Buying existing shares or a used house adds to GDP."** It does not. The buyer gives up money and gets an asset; the seller gives up the asset and gets money. Nothing new was produced. If resales counted, two people could raise GDP without limit by selling one house back and forth. A new service attached to the sale, such as a broker's work, does count.

**"Every government payment is a government purchase."** Apply one test: does government obtain a newly produced good or service in return?

| Payment | Return for government | In $G$? |
| --- | --- | --- |
| Nurse's salary | Nursing work | Yes |
| New bridge | Construction | Yes |
| Retirement pension | No new work now | No |
| Cash aid to a family | Nothing produced | No |
| Interest on government debt | No new good or service counted | No |

A transfer can still lead to GDP later. If a retiree spends the pension on a new meal, the meal is counted in $C$. Counting the pension as well would record the same money twice against one meal.

**"A new bank loan is new income."** A bank creates a deposit when it lends; it does not merely hand over another saver's cash. That creates money, an asset and a matching debt, but no output. GDP changes only if new goods or services are produced. Spending the loan on a newly built home adds to $I$; spending it on an old home adds nothing for the home itself.

### Exit Check (Production & Transfer)

> [!question] Explain the causal chain  
> A firm produces ₱1,000 of new furniture but sells only ₱600. In three or four sentences, explain why spending on final output still equals income generated.

> [!check]- Answer & Why  
> The ₱600 sold is recorded as final spending by buyers. The unsold ₱400 is recorded as inventory investment, as if the firm had bought its own output. Total spending on output is therefore ₱1,000. That same ₱1,000 of value is assigned to suppliers, workers, property owners, lenders and, as the remainder, the firm's profit.
>
> **Why it matters:** the identity does not require every good to find an outside buyer. Unsold output may lead the firm to produce less **later**, but that is a change in a later flow.

> [!question] Transfer to a new case  
> A government announces a ₱100 billion rescue package:
>
> - ₱60 billion in cash to households
> - ₱30 billion for bridges built this year
> - ₱10 billion to buy existing bank shares from their current owners
>
> A commentator says, "This adds ₱100 billion of government purchases to GDP." Evaluate the claim.

> [!check]- Answer & Why  
> The claim is wrong. Only the **₱30 billion** of bridge construction is a government purchase.
>
> - The ₱60 billion is a transfer. Any part spent on new output is counted when that spending happens, as $C$ or, for a new home, $I$.
> - The ₱10 billion exchanges money for existing financial assets. It is neither $G$ nor $I$.
>
> The package's size measures money paid out. $G$ measures new goods and services that government obtains. The ₱30 billion is the direct purchase, not an estimate of the package's full effect on the economy.

### Retention Anchors

**Core primitives**

- **GDP:** market value of final goods and services newly produced within an economy in a period.
- **$C$:** households' new goods and services, excluding new homes.
- **$I$:** new equipment, buildings, homes and additions to inventories.
- **$G$:** new goods and services obtained by government.

**Causal edges**

- Final spending → business receipts → supplier payments and incomes, with profit as the remainder.
- Unsold output → inventory investment → spending and income still match.
- Less production → less income generated from that production.

**Boundary conditions**

- Resales of assets and goods, transfers and loans do not count by themselves; new services attached to them do.
- $Y = C + I + G$ applies here because the economy is closed.
- The equality with income used a simplified economy. Real accounts also include taxes on production and allowances for wear in the income total, and separately measured spending and income can differ by a **statistical discrepancy** (measurement error).
- The identity tells you that the totals match. By itself, it does not tell you **why** they rose or fell.

## The Multiplier and the Paradox of Thrift

## The Multiplier and the Paradox of Thrift

### Advance Organizer

**Where this sits:** Unit 15, inside *Spending, Income, and the Business Cycle*.

**Refresher:** Every peso one person spends is a peso of income for someone else, so total income and total spending on newly produced goods and services are two views of the same flow.

**Problem solved:** In 2008–09, lending stalled and spending fell. US household net worth, meaning what households own minus what they owe, dropped by nearly $14 trillion from its 2007 peak. Families responded by holding back, and the share of after-tax income they saved roughly doubled. This unit explains why one cut in spending can lower total income by *more* than the original cut, and why a careful choice by each family can hurt families as a group. [brookings](https://www.brookings.edu/articles/economic-fears-lead-to-a-surge-in-household-saving/)[econ2.jhu.edu](https://www.econ2.jhu.edu/people/ccarroll/papers/cssUSSaving)

> [!question] Entry Prediction  
> A town has no government and no outside trade. Households spend 80 centavos of each extra peso of income. All households then decide to spend ₱200 less per month at every income level, so as to save more. Businesses keep buying the same amount of new equipment.
>
> After the town adjusts, has total monthly saving (A) risen by ₱200, (B) risen by less than ₱200, (C) stayed the same, or (D) fallen? Commit to one, and say why.

> [!check]- Answer & Why  
> **(C), it stays the same.** Each household's spending cut is another household's income cut. Income keeps falling until households, now poorer, are saving only as much in total as before. Here monthly income falls by ₱1,000. The worked example below shows each step.

### Concrete-to-Abstract Model

#### A grounded case: one oven

A bakery borrows ₱1,000 and orders a new oven from a local builder. The loan creates a new deposit, and the builder is paid with it.

The builder now has ₱1,000 of new income. She spends 80% of it at the grocer and saves the rest. The grocer spends 80% of what he receives at the tailor, and so on.

| Round | Who earns | New income | Spent onward | Saved |
| --- | --- | --- | --- | --- |
| 1 | Oven builder | ₱1,000 | ₱800 | ₱200 |
| 2 | Grocer | ₱800 | ₱640 | ₱160 |
| 3 | Tailor | ₱640 | ₱512 | ₱128 |
| 4 | Barber | ₱512 | ₱409.60 | ₱102.40 |
| … | … | shrinking | shrinking | shrinking |
| **All rounds** |  | **₱5,000** | **₱4,000** | **₱1,000** |

The **marginal propensity to consume (MPC)** is the share of one *extra* peso of income that gets spent on consumption. "Marginal" means "extra", and "propensity" means "tendency". Here the MPC is 0.8.

```mermaid
flowchart LR
    A["New spending: ₱1,000 oven"] --> B["Income ₱1,000"]
    B -->|"spend 0.8"| C["Income ₱800"]
    B -->|"save 0.2"| S["Drops out of the chain"]
    C -->|"spend 0.8"| D["Income ₱640"]
    C -->|"save 0.2"| S
    D -->|"spend 0.8"| E["Smaller rounds continue"]
    D -->|"save 0.2"| S
    E -->|"save 0.2 each time"| S
```

The same money can pass from hand to hand. The rounds add up **income**, which is a flow, and do not mean that ₱5,000 of new money was created.

#### From rounds to one equation

Let $\Delta$ mean "change in", $\Delta Y$ the total change in income, $\Delta A$ the first change in spending, and $c$ the MPC.

Total new income is the first spending plus everything re-spent out of new income:

$$
\Delta Y = \Delta A + c\,\Delta Y
$$

Gather the $\Delta Y$ terms:

$$
(1-c)\,\Delta Y = \Delta A
$$

$$
\Delta Y = \frac{1}{1-c}\,\Delta A
$$

The **spending multiplier** is the total change in income divided by the first change in spending. In this simple town it equals $1/(1-c)$, so $1/(1-0.8) = 5$.

**The invariant:** the rounds stop growing when the amounts that have dropped out add up to the first injection. Here, $0.2 \times 5{,}000 = 1{,}000$.

This simple version assumes that idle workers and equipment can produce more, prices stay put, interest rates do not respond, and $c$ is at least 0 but less than 1. The chain also works in reverse: cancel a ₱1,000 order and income can fall by up to ₱5,000.

#### When everyone saves at once

Picture a stadium. One spectator stands and sees better. If everyone stands, nobody gains a view, and everyone is less comfortable.

<!-- tapestry-visual:start id=ch02.it03.v1 -->
![Left, one standing spectator sees over a seated crowd. Right, the whole crowd stands and strains, and no one sees better than before.](Attachments/ch02_it03_v1.jpg)
*What works for one person can fail when everyone does it at once.*
<!-- tapestry-visual:end id=ch02.it03.v1 -->

**How it maps:** standing is like cutting spending to save. One household doing it gets ahead. When every household does it, each one's effort undercuts the others.

**Where the analogy breaks:** the game on the field stays the same however people stand. An economy's total income can actually *shrink* when spending is cut. Also, extra saving is not always self-defeating, as the boundary conditions below show.

The **paradox of thrift** is this: if everyone tries to save more at once, total income falls, and total saving may fail to rise.

### Worked → Faded Practice + Misconception Repair

#### Worked example: the Entry Prediction town

Monthly consumption is $C = 2{,}000 + 0.8Y$. The ₱2,000 is baseline spending that happens whatever income is. Businesses buy ₱1,000 of new equipment, called investment, $I$.

**Step 1. Find income before the change.** Why: with no government or trade, all spending is consumption plus investment, and spending equals income.

$$
Y = 2{,}000 + 0.8Y + 1{,}000 \;\Rightarrow\; 0.2Y = 3{,}000 \;\Rightarrow\; Y = 15{,}000
$$

**Step 2. Find saving.** Why: saving is income not consumed. Consumption is $2{,}000 + 0.8(15{,}000) = 14{,}000$, so saving is $1{,}000$.

**Step 3. Apply the thrift decision.** Why: baseline spending falls to ₱1,800, while the MPC stays 0.8.

$$
Y = 1{,}800 + 0.8Y + 1{,}000 \;\Rightarrow\; Y = 14{,}000
$$

**Step 4. Recheck saving.** Consumption is $1{,}800 + 0.8(14{,}000) = 13{,}000$, so saving is still $1{,}000$.

|  | Before | After |
| --- | --- | --- |
| Income | ₱15,000 | ₱14,000 |
| Consumption | ₱14,000 | ₱13,000 |
| Saving | ₱1,000 | ₱1,000 |
| Saving as share of income | 6.7% | 7.1% |

The ₱200 cut was multiplied by 5 into a ₱1,000 fall in income. The saving *share* rose, but the saving *amount* did not.

#### Your turn (faded)

> [!question] Complete steps 3 and 4  
> $C = 500 + 0.75Y$ and $I = 400$. Before the change, $Y = 3{,}600$ and saving is $400$. Baseline spending then falls from ₱500 to ₱400.
>
> 1. Find the new income.
> 2. Find the new saving.
> 3. What happens to saving if businesses, seeing weaker sales, also cut investment to ₱350?

> [!check]- Answer & Why
>
> 1. $Y = 400 + 0.75Y + 400$, so $0.25Y = 800$ and $Y = 3{,}200$. The ₱100 cut is multiplied by 4.
> 2. $C = 400 + 0.75(3{,}200) = 2{,}800$, so saving is still $400$. Investment did not change, and in this town saving must equal it.
> 3. $Y = (400 + 350)/0.25 = 3{,}000$ and saving is $350$. **Trying to save more has lowered total saving**, because weaker sales reduced investment.

#### Misconception 1: "Prudent for one household means prudent for the whole economy"

If one family among thousands saves ₱100 more, its own income barely changes, so its saving rises. The lost sales are spread across other people. When all families do it, the lost sales *are* their incomes.

You might object: "Saved money goes to the bank, and the bank lends it out." Not spending leaves a deposit in your account instead of moving it to a seller's account. It creates no new funds. Banks create deposits when they lend, and lending depends on creditworthy borrowers and on bank capital. Using savings to repay a loan also destroys money. After 2007, the rise in US saving largely showed up as households reducing debt. [nber](https://www.nber.org/chapters/c12525)

The 2008–09 episode illustrates the pressure but is **not a clean test** of the paradox. Wealth, lending, and investment were all falling together, and other parts of the economy shifted too. In dollar terms, US personal saving actually rose.

The household comparison also misleads for governments. A government's purchases are other people's income, so cutting them can shrink the incomes its tax collections come from. This does **not** mean governments can borrow without limit. Rollover trouble and default remain possible.

#### Misconception 2: "The multiplier is a fixed constant"

What matters is the share of each extra peso of income that is **re-spent on goods and services produced at home**. Call it $d$. The multiplier is then $1/(1-d)$. Taxes, saving, and purchases of imports all make $d$ smaller.

| Re-spent at home, $d$ | Multiplier |
| --- | --- |
| 0.8 | 5 |
| 0.5 | 2 |
| 0.2 | 1.25 |

A smaller multiplier from imports does not make imports a loss. The buyer receives goods. Likewise, a trade deficit (buying more from abroad than selling there) is not by itself a measure of economic loss.

**A real episode:** around 2010, several euro-area countries planned spending cuts and tax increases. Sharing one currency, a member could not set its own interest rate or let its own currency become cheaper to support sales. In 2012–13, IMF economists found that growth had disappointed forecasts more where the planned tightening was larger. Their reading was that forecasters had assumed multipliers that were far too small. The IMF's October 2012 estimate put them at about 0.9 to 1.7, against roughly 0.5 implied in forecasts. The same authors noted a weaker pattern in later years, possibly partly because multipliers had shrunk. [imf](https://www.imf.org/en/Publications/WP/Issues/2016/12/31/Growth-Forecast-Errors-and-Fiscal-Multipliers-40200)[nber](https://www.nber.org/papers/w18779.pdf)

These real-world values are far below 5. The town example is built to show the mechanism, not to estimate any country.

### Exit Check (Production & Transfer)

> [!question] A. Explain the cause  
> After a currency scare, a columnist writes: "Saving more is wise for a family, so the nation will be richer if every family saves 10% more, starting now." Explain the causal chain the columnist misses. Then name one condition under which total income need **not** fall.

> [!check]- Answer & Why  
> **Missed chain:** families spend less → sellers earn less → those sellers spend less → income falls by a multiple of the first cut. Total saving may not rise, and can fall if businesses also cut investment.
>
> **When income need not fall:** other spending rises by as much as consumption falls. For example, a central bank lowers its policy rate and businesses with good prospects borrow to invest more, or foreign buyers buy more of the country's goods. Then saving more can go along with more new equipment and higher future production. This offset is not automatic. It is weaker when lending is impaired or the policy rate is already near zero.

> [!question] B. Apply it to a new case  
> Two countries each get ₱10 billion of new investment spending. In country Hilaga, 0.6 of each extra peso of income is re-spent at home. In country Timog, which buys much more from abroad, the share is 0.2. Estimate each change in income and explain the gap.

> [!check]- Answer & Why  
> **Hilaga:** $10/(1-0.6) = 25$, so ₱25 billion.
>
> **Timog:** $10/(1-0.2) = 12.5$, so ₱12.5 billion.
>
> In Timog, more of each round leaves the home spending chain, so later rounds shrink faster. Some of that spending becomes income for foreign sellers. This does not show that Timog is worse off from trading. It shows only that new spending raises Timog's *home* income by less. Both figures assume spare capacity, steady prices, and no interest-rate response.

### Retention Anchors

**Core primitives**

- **MPC:** the share of an extra peso of income spent on consumption.
- **Multiplier:** total change in income ÷ first change in spending. It is $1/(1-d)$ in the simple model.
- **Paradox of thrift:** a general attempt to save more can lower income without raising total saving.

**Causal edges**

- Spending cut → someone's income falls → that person spends less → further rounds.
- Larger $d$ → slower fading of rounds → larger multiplier.
- Weaker sales → possible investment cut → total saving can fall.

**Boundary conditions**

- The full multiplier needs idle resources, steady prices, and no offsetting interest-rate response.
- The paradox bites hardest when other spending does not rise to replace lost consumption.
- Rounds take time, and real multipliers differ by country and period.
- What is true for one household need not be true for all households together.

## Potential Output and the Output Gap

## Potential Output and the Output Gap

### Advance Organizer

You already have two pieces of the business cycle:

- **2008–09:** when lending stalls, spending falls.
- **Spending is income:** one purchase is someone else's income, and gross domestic product (GDP) adds up spending on newly produced goods and services.

The missing piece is a **yardstick**. Is real GDP of $475 billion weak, normal or too hot? The number alone cannot say. You need to compare it with what the economy could keep producing.

That comparison matters when you judge a central bank's decision. A policy interest rate that makes sense for an economy with idle workers can be a mistake for one that is already stretched.

> [!question] Entry Prediction  
> Before the 2008–09 recession, US unemployment was about 5%. It peaked at 10% in late 2009. Real GDP had already stopped falling and started rising in mid-2009.
>
> By mid-2011, after two years of rising GDP, was unemployment (a) back near 5%, (b) about 7%, or (c) still about 9%? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **(c), about 9%.** Rising GDP is not enough to bring unemployment down quickly. The economy's capacity to produce also keeps growing, so GDP has to grow *faster than that capacity* to close the hole. After 2009 it did so only slowly.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: one bakery

A bakery with 10 bakers comfortably makes **1,000 loaves a week**. Ovens get maintained, people take days off, and the pace can continue all year.

- In a quiet week it sells 900 loaves. An oven sits cold and bakers have their hours cut.
- In a rush it bakes 1,100 loaves using night shifts and skipped maintenance. It struggles to find extra staff and is tempted to raise prices.
- With everyone working flat out, it might manage 1,400 loaves for a few days.

The useful benchmark is **1,000, not 1,400**. It is the level that can be *sustained*.

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![Three views of one bakery: underused, running at a sustainable pace, and overstretched.](Attachments/ch02_it04_v1.jpg)
*Potential is the pace that can last, not the most that can be squeezed out.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

In the picture, the cold oven stands for unused workers and machines, the normal shift for potential output, and the unsustainable overtime for overheating. The analogy breaks in two places. One bakery can hire from other businesses, while a whole economy has a shared pool of workers. And an economy's sustainable level usually grows every year.

#### Representational: the whole economy over time

Now replace loaves with real GDP, meaning output measured with price changes removed.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 360" width="100%" role="img" aria-label="Actual real GDP moving above and below potential output over time (svg_diagram)">  
<title>Actual and potential output (svg_diagram)</title>  
<text x="60" y="24" font-size="15" font-weight="bold" fill="currentColor">Actual vs. potential output (svg_diagram)</text>  
<path d="M60,40 L60,310 L630,310" fill="none" stroke="currentColor" stroke-width="1.5" />  
<text x="345" y="340" font-size="13" text-anchor="middle" fill="currentColor">Time</text>  
<text x="22" y="180" font-size="13" text-anchor="middle" transform="rotate(-90 22 180)" fill="currentColor">Real GDP</text>  
<path d="M60,270 L600,80" fill="none" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 6" />  
<path d="M60,270 C90,250 110,215 150,214 C185,213 205,208 230,211 C260,215 290,235 330,232 C380,228 420,175 520,108 C550,94 575,88 600,80" fill="none" stroke="`#2563eb`" stroke-width="3" />  
<text x="80" y="185" font-size="13" fill="currentColor">Above: overheating</text>  
<text x="300" y="260" font-size="13" fill="currentColor">Below: slack</text>  
<circle cx="318" cy="232" r="5" fill="`#2563eb`" />  
<path d="M318,237 L318,282" stroke="currentColor" stroke-width="1" />  
<text x="318" y="298" font-size="12" text-anchor="middle" fill="currentColor">GDP starts rising here, still slack</text>  
<path d="M390,50 L425,50" stroke="`#d97706`" stroke-width="3" stroke-dasharray="8 6" />  
<text x="433" y="54" font-size="12" fill="currentColor">Potential output</text>  
<path d="M390,70 L425,70" stroke="`#2563eb`" stroke-width="3" />  
<text x="433" y="74" font-size="12" fill="currentColor">Actual real GDP</text>  
</svg>

The vertical distance between the two lines is what you care about. The dot shows that the economy can be **growing and still far below** where it could sustainably be.

#### Abstract: the invariant rules

**Potential output** is the real GDP an economy can sustain when workers and machines are used at a normal intensity, without steadily building pressure for prices to rise faster.

The **output gap** is how far actual output is from potential, as a share of potential:

$$
\text{Output gap} = \frac{\text{Actual real GDP} - \text{Potential output}}{\text{Potential output}} \times 100\%
$$

| Gap | Name | Unemployment | Price pressure |
| --- | --- | --- | --- |
| Negative | **Slack** (spare capacity) | Above its normal rate | Price rises tend to slow |
| About zero | At potential | Near its normal rate | No extra push from the gap |
| Positive | **Overheating** (stretched capacity) | Below its normal rate | Price rises tend to speed up |

The **normal unemployment rate** is the rate that goes with potential output (economists often call it the *natural rate*). It is above zero.

The **output–unemployment link** says that lower output relative to potential usually comes with higher unemployment. A common rough rule, known as **Okun's law**, is:

$$
u \approx u_n - 0.5 \times \text{gap}
$$

Here $u$ is the unemployment rate and $u_n$ is the normal rate. A gap of $-4\%$ suggests unemployment about 2 percentage points above normal. The 0.5 is an illustrative value that differs across countries and periods.

#### Worked example: growing but getting worse

Meridia is an invented economy. Its potential output is $500 billion, actual real GDP is $475 billion, and its normal unemployment rate is 5%.

**Step 1: Find the gap.** Divide by potential, because potential is the yardstick.

$$
\frac{475-500}{500}\times 100\% = -5\%
$$

**Step 2: Classify.** The gap is negative, so there is slack.

**Step 3: Estimate unemployment.** Weak sales mean firms need fewer workers.

$$
u \approx 5 - 0.5(-5) = 7.5\%
$$

**Step 4: Judge price pressure.** Firms have spare capacity and many people want jobs, so there is less reason to raise prices or pay quickly. Price rises tend to slow.

**Step 5: Move forward one year.** Potential grows 2% to $510 billion. Actual GDP grows only 1\% to $479.75 billion. Both lines moved, so recompute both.

$$
\frac{479.75-510}{510}\times 100\% \approx -5.9\%
$$

$$
u \approx 5 - 0.5(-5.9) \approx 8.0\%
$$

**Conclusion:** GDP rose, yet slack widened and unemployment increased. The **level** of the gap tells you whether unemployment is above or below normal. The **change** in the gap tells you which way unemployment is likely to move.

#### Faded example: your turn

> [!question] Complete steps 2–4  
> Corvia has potential output of $800 billion, actual real GDP of $816 billion and a normal unemployment rate of 6%. Use the 0.5 rule.
>
> 1. **Gap (done for you):** $(816-800)/800 = +2\%$, so the economy is overheating.
> 2. Estimate unemployment.
> 3. Next year potential grows 2%, while actual real GDP stays flat. Find the new gap.
> 4. Say what happens to unemployment and price pressure.

> [!check]- Answer & Why  
> 2. $u \approx 6 - 0.5(2) = 5\%$. Stretched firms hire more, pushing unemployment below normal.  
> 3. Potential becomes $800 \times 1.02 = 816$. Actual is still 816, so the **gap is 0%**.  
> 4. Unemployment rises toward 6%, and the extra upward pressure on prices fades.
>
> Output never fell, but unemployment still rose. Capacity grew and production did not keep up with it.

### First-Principles Mechanism & Misconceptions

#### Why the gap moves jobs and prices

```mermaid
flowchart TD
    A["Total spending relative to potential"] --> B{"Output gap"}
    B -->|"Negative: slack"| C["Sales below sustainable capacity"]
    C --> D["Firms need fewer workers"]
    D --> E["Unemployment above normal"]
    E --> F["Pay and price rises tend to slow"]
    B -->|"Positive: overheating"| G["Production stretched past normal"]
    G --> H["Firms compete for scarce workers"]
    H --> I["Unemployment below normal"]
    I --> J["Pay and price rises tend to speed up"]
```

Output can exceed potential for a while through overtime, delayed maintenance and hiring people who would normally still be searching. These measures become costly: people tire, machines break, and employers bid against each other for staff.

Note the wording about prices. Slack usually means prices rise **more slowly**. It does not have to mean that prices fall.

#### Misconception 1: "Potential output is the most the economy can physically produce"

> [!question] Predict  
> If potential were a physical ceiling, could the output gap ever be positive?

> [!check]- Answer & Why  
> **Refute:** No, it could not, yet economies do run above potential. During the Second World War, US unemployment fell to about 1% in 1944 as production was pushed to an extraordinary pace. Price controls held down many of the price rises that would otherwise have shown.
>
> **Repair:** Potential is a **sustainable** level. It is like a pace you can hold for a long run, not your fastest sprint.

#### Misconception 2: "A healthy economy has zero unemployment"

> [!question] Predict  
> Suppose every firm is selling exactly what it can sustainably produce. Is anyone still looking for work?

> [!check]- Answer & Why  
> **Refute:** Yes. New graduates search for first jobs, people quit to find better ones, some firms close while others open, and some workers' skills or locations do not match the vacancies.
>
> **Repair:** At potential, unemployment is at its **normal rate**, above zero. That rate can change with training, job-matching and labor-market rules. "Normal" does not mean painless or unchangeable.

#### Boundary conditions

- **Potential is estimated, never directly observed.** Estimates get revised. Athanasios Orphanides' research argues that US policymakers in the 1970s overestimated potential, so they saw more slack than there really was.
- **Potential can grow, stall or fall.** It depends on the number of workers, the stock of equipment and productivity (output from each hour of work). A destructive earthquake can lower it.
- **The gap is one source of price pressure.** A jump in imported oil costs can push prices up even when there is slack. Read the gap's effect as *other things equal*.
- **The unemployment link is approximate.** In 2009 German GDP fell by more than 5%, but unemployment rose only slightly, helped by programs that cut hours instead of jobs. The link also tends to be weaker where informal work and self-employment are common.

### Contrasting Cases

| Case | What happened | Correct reading | Deciding feature |
| --- | --- | --- | --- |
| **US, late 2009** | Credit was tight, spending had fallen and unemployment reached 10% | Large slack | Output well below sustainable capacity |
| **US, late 1960s** | Tax cuts and Vietnam War spending lifted total spending; unemployment stayed below 4% during 1966–69 and price rises sped up | Overheating | Spending pressed against capacity |
| **Non-example: "GDP grew 5%!"** | No information about potential or the starting gap | Cannot classify | A growth rate is not a gap |
| **Non-example: a low-income country** | GDP per person is low, but workers and equipment are used at a sustainable rate | Not necessarily slack | Potential can itself be low |
| **Edge case: factories destroyed** | Actual output drops sharply, and so does capacity | The gap may change little, or even turn positive | Both lines can move |

The last row is why "GDP fell" does not automatically mean "there is more slack."

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain why output above potential builds price pressure and cannot easily last.

> [!check]- Answer & Why  
> Production relies on unusual effort: overtime, postponed maintenance and very intensive hiring. Firms compete for scarce workers and equipment, which raises costs and encourages faster price rises. The strain on people and machines is why the pace is hard to maintain.

> [!question] 2. Discrimination  
> Classify each as slack, overheating or not enough information.
>
> - A. Actual output is 291 and potential is 300.
> - B. Real GDP fell 2% last year.
> - C. Actual output is 412 and potential is 400.

> [!check]- Answer & Why
>
> - **A: Slack.** The gap is $-9/300 = -3\%$.
> - **B: Not enough information.** You do not know the starting gap or what happened to potential. A fall often signals growing slack, but it does not prove it.
> - **C: Overheating.** The gap is $+12/400 = +3\%$.

> [!question] 3. Novel transfer  
> A central bank believes output is 2% **above** potential and is considering a higher policy interest rate. New evidence shows potential is actually 3% higher than it thought. Actual output is unchanged. What is the revised diagnosis, and how does it affect the case for raising the rate?

> [!check]- Answer & Why  
> Set the old potential to 100. Actual output is 102 and revised potential is 103:
>
> $$
> \text{gap} = \frac{102-103}{103}\times 100\% \approx -1\%
> $$
>
> The diagnosis flips from overheating to **mild slack**. The gap now suggests unemployment slightly above normal and weaker price pressure, so the case for raising the rate is **weaker**. This does not settle the decision, because other sources of price pressure may remain.

> [!question] 4. Spiral link: reading a graph  
> An economy starts at potential. A chart titled "Economy roars back" shows real GDP growth of $-4\%$ in Year 1 and $+1.5\%$ in Year 2. Potential grows 2% in both years. Did slack shrink in Year 2?

> [!check]- Answer & Why  
> **No, it widened.** The line jumps upward because it plots a **rate of change**, not the level of output. Start both levels at 100:
>
| Year | Actual | Potential | Gap |
| --- | --- | --- | --- |
| 1 | 96.00 | 102.00 | about $-5.9\%$ |
| 2 | 97.44 | 104.04 | about $-6.3\%$ |
>
> Actual output grew more slowly than potential, so unemployment would tend to rise further.

### Retention Anchors

**Primitives**

- **Potential output:** the sustainable level of real GDP.
- **Output gap:** (actual − potential) ÷ potential.
- **Normal unemployment:** the above-zero rate that goes with potential.

**Causal edges**

- Negative gap → unemployment above normal → price rises tend to slow.
- Positive gap → unemployment below normal → price rises tend to speed up.
- Actual growing faster than potential → gap moves upward → unemployment tends to fall.
- Actual growing more slowly than potential → gap moves downward → unemployment tends to rise.

**Refuted misconceptions**

- Potential is **not** a physical maximum.
- A healthy economy does **not** have zero unemployment.
- Positive GDP growth does **not** by itself mean slack is shrinking.

**One-line test:** Where is actual relative to potential, and which way is that gap moving?

## Drawing the Episodes: Aggregate Demand and Supply

## Drawing the Episodes: Aggregate Demand and Supply

### Advance Organizer

**Where you are:** Chapter 2, on spending, income and the business cycle.

**What you bring:**

- **Supply and demand:** a market price settles where the quantity buyers want equals the quantity sellers offer.
- **Output gap:** this is actual output compared with **potential output**, what the economy can produce at a normal, sustainable pace.

**The problem this solves:** the multiplier shows how a fall in spending can grow, but it says nothing about prices. You need a picture that predicts **output and prices together**.

> [!question] Entry Prediction  
> Consider two events in an economy that imports its oil:
>
> - **A:** lenders pull back, and households and firms cut spending.
> - **B:** the price of oil suddenly quadruples.
>
> Both reduce output. Do prices move the same way in both? Write down your answer and one reason.

> [!check]- Answer & Why  
> **No.** In A, sellers face fewer customers, which pushes prices down. In B, producing and transporting almost everything costs more, which pushes prices up.
>
> The fall in output looks alike, but the cause differs. The direction of prices helps you identify it.

### Concrete-to-Abstract Model

#### Two real recessions (United States)

|  | 1973–75: oil shock | 2007–09: credit crunch |
| --- | --- | --- |
| Trigger | Oil price roughly quadrupled | Lending stalled, spending fell |
| Output | Fell about 3% | Fell about 4% |
| Prices | Rose sharply, about 9–11% in 1974 | Dropped in late 2008, then barely rose in 2009 |

To draw these, we need two economy-wide measures:

- **Real GDP** (horizontal axis): the quantity of output, with price changes removed.
- **Price level** (vertical axis): the average price of that output, tracked by a price index (base year = 100).

#### Curve 1: Aggregate demand (AD)

**Aggregate demand** is the total quantity of output that buyers want to purchase at each possible price level, other things equal. "Aggregate" means added up across the whole economy. The buyers are households, firms, government and foreigners.

AD slopes **down**. A higher price level reduces the quantity demanded for three reasons:

1. **Money buys less.** People's cash and deposits stretch less far, so they spend less.
2. **Interest rates tend to rise.** The same shopping now needs more money, which makes money scarcer to borrow. The central bank may also raise its policy rate. Borrowing for houses and machines falls.
3. **Foreign goods look cheaper.** Buyers at home and abroad switch away from this country's products.

#### Curve 2: Short-run aggregate supply (SRAS)

**Short-run aggregate supply** is the total quantity firms are willing to produce at each price level, while many wages, rents and supplier contracts are still fixed at old amounts. That period is what "short run" means here.

SRAS slopes **up**. If selling prices rise while many costs stay put, each extra unit earns more, so firms produce more.

#### Two kinds of shock

A **shock** is an event that moves a curve. **Demand shock versus supply shock** comes down to what the event changes first.

|  | Demand shock (moves AD) | Supply shock (moves SRAS) |
| --- | --- | --- |
| What changes | How much buyers want at each price level | What it costs, or whether it is possible, to produce |
| Leftward examples | Tighter lending, more saving, higher policy rate, lower government purchases, fewer export orders | Costlier oil, higher wages across the economy, disaster, forced shutdown |
| Rightward examples | Easier credit, more confidence, higher government purchases | Cheaper oil, better technology |

A change in the **price level** alone moves you *along* a curve. A change in anything else listed above *shifts* a curve.

**(svg_diagram) One shock at a time: E1 is before, E2 is after**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 310" role="img" aria-label="Left panel: aggregate demand shifts left, lowering both price level and output. Right panel: short-run aggregate supply shifts left, raising the price level and lowering output." font-family="sans-serif" font-size="12" fill="currentColor">  
 <title>Demand shock versus supply shock (svg_diagram)</title>  
 <text x="170" y="18" text-anchor="middle" font-weight="bold">Demand shock: AD shifts left</text>  
 <text x="490" y="18" text-anchor="middle" font-weight="bold">Supply shock: SRAS shifts left</text>  
 <path d="M40 40 V265 H305 M360 40 V265 H625" stroke="currentColor" fill="none" stroke-width="1.5" />  
 <text x="10" y="34">Price level</text>  
 <text x="330" y="34">Price level</text>  
 <text x="305" y="282" text-anchor="end">Real GDP</text>  
 <text x="625" y="282" text-anchor="end">Real GDP</text>  
 <path d="M180 50 V265 M500 50 V265" stroke="currentColor" stroke-width="1" stroke-dasharray="2 4" opacity="0.6" />  
 <text x="180" y="298" text-anchor="middle">Potential</text>  
 <text x="500" y="298" text-anchor="middle">Potential</text>  
 <path d="M70 250 L270 70" stroke="`#dc2626`" stroke-width="2.5" />  
 <text x="272" y="66" fill="`#dc2626`">SRAS</text>  
 <path d="M90 70 L270 232" stroke="`#2563eb`" stroke-width="2.5" />  
 <text x="272" y="244" fill="`#2563eb`">AD1</text>  
 <path d="M60 97 L210 232" stroke="`#2563eb`" stroke-width="2.5" stroke-dasharray="7 4" />  
 <text x="212" y="246" fill="`#2563eb`">AD2</text>  
 <path d="M112 97 H72" stroke="currentColor" stroke-width="1.5" />  
 <path d="M66 97 l9 -4 v8 z" />  
 <path d="M40 151 H180 M40 178 H150 M150 178 V265" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.5" />  
 <circle cx="180" cy="151" r="4" />  
 <text x="188" y="155">E1</text>  
 <circle cx="150" cy="178" r="4" />  
 <text x="142" y="196" text-anchor="end">E2</text>  
 <path d="M410 70 L590 232" stroke="`#2563eb`" stroke-width="2.5" />  
 <text x="592" y="244" fill="`#2563eb`">AD</text>  
 <path d="M390 250 L590 70" stroke="`#dc2626`" stroke-width="2.5" />  
 <text x="590" y="66" fill="`#dc2626`">SRAS1</text>  
 <path d="M370 214 L530 70" stroke="`#dc2626`" stroke-width="2.5" stroke-dasharray="7 4" />  
 <text x="530" y="62" fill="`#dc2626`">SRAS2</text>  
 <path d="M562 90 H518" stroke="currentColor" stroke-width="1.5" />  
 <path d="M512 90 l9 -4 v8 z" />  
 <path d="M360 151 H500 M360 124 H470 M470 124 V265" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" opacity="0.5" />  
 <circle cx="500" cy="151" r="4" />  
 <text x="508" y="155">E1</text>  
 <circle cx="470" cy="124" r="4" />  
 <text x="462" y="118" text-anchor="end">E2</text>  
</svg>

#### The invariant

| One curve shifts | Output | Price level | Direction |
| --- | --- | --- | --- |
| AD right | up | up | Together |
| AD left | down | down | Together |
| SRAS right | up | down | Opposite |
| SRAS left | down | up | Opposite |

**Demand shifts move output and prices together. Supply shifts move them apart.**

In real economies the price level usually drifts upward over time. So read "price level down" as **lower than it would otherwise have been**, which may show up as slower price rises.

Use this routine on any episode:

```mermaid
flowchart TD
    A["Described event"] --> B{"What does it change first?"}
    B -->|"Desire to buy"| C["Shift AD"]
    B -->|"Cost or ability to produce"| D["Shift SRAS"]
    B -->|"Both"| E["Shift both curves"]
    C --> F["Choose left or right"]
    D --> F
    E --> F
    F --> G["Find the new crossing"]
    G --> H["Read output and price level"]
    H --> I["Compare output with potential"]
```

### Worked → Faded Practice + Misconception Repair

#### Worked example: the 2008 credit crunch

The numbers below are invented to make the logic visible. Output is in billions, and potential output is $1,000 billion.

**Step 1: Name what changed first.** Banks tighten lending, and worried households try to save more.

Banks do not simply pass savers' money along: a new loan *creates* a deposit. So fewer new loans, while old ones are still being repaid, means less deposit money and less spending.

**Step 2: Choose the curve.** The event changes the desire and ability to *buy*. **AD shifts left.** Production costs have not changed first, so SRAS stays.

**Step 3: Size the shift.** Planned spending first falls by $80 billion. The marginal propensity to consume (the share of extra income that gets spent) is 0.6.

$$
\text{Multiplier}=\frac{1}{1-0.6}=2.5 \qquad 2.5\times 80=200
$$

At each price level, buyers now want $200 billion less. This includes the paradox of thrift: one household's reduced spending is another's reduced income.

**Step 4: Find the new crossing.**

| Price level | AD before | AD after | SRAS |
| --- | --- | --- | --- |
| 90 | 1,100 | **900** | **900** |
| 95 | 1,050 | 850 | 950 |
| 100 | **1,000** | 800 | **1,000** |
| 105 | 950 | 750 | 1,050 |
| 110 | 900 | 700 | 1,100 |

At the old price level of 100, firms offer 1,000 but buyers want only 800. Unsold goods push prices down until the quantities match at **price level 90, output 900**.

**Step 5: Interpret.** The output gap is $(900-1000)/1000=-10\%$, so unemployment rises.

AD shifted by 200, but output fell by only 100. Lower prices restored some purchases (movement along the new AD), while firms cut production (movement along SRAS).

#### Faded step 1: the 1973 oil shock

> [!question] Complete the episode  
> Start from price level 100 and output 1,000. Oil becomes far more expensive. At each price level, firms will now produce $200 billion **less** than before.
>
| Price level | AD | SRAS before | SRAS after |
| --- | --- | --- | --- |
| 90 | 1,100 | 900 | ? |
| 100 | 1,000 | 1,000 | ? |
| 110 | 900 | 1,100 | ? |
>
> 1. Which curve shifts, and why?
> 2. Fill in the last column.
> 3. Find the new price level, output and output gap.

> [!check]- Answer & Why
>
> 1. **SRAS shifts left**, because oil raises the cost of producing at any given selling price.
> 2. The new column is **700, 800, 900**.
> 3. AD equals SRAS at **price level 110, output 900**. The gap is $-10\%$.
>
> Output is the same as in the credit crunch example, but prices moved the other way. At the old price level of 100, buyers want 1,000 while firms offer only 800. That shortage pushes prices up.

#### Faded step 2: the 2020 shutdowns

In spring 2020, many businesses could not operate **and** many people stopped spending. US output fell about 8% in one quarter, unemployment neared 15%, and the price level dipped about 1%.

> [!question] Two curves at once  
> Start again from the original schedules. AD shifts left by 300 and SRAS shifts left by 200.
>
> 1. Calculate both new quantities at price levels 90, 95 and 100.
> 2. Find the new price level and output.
> 3. Swap the sizes (AD by 200, SRAS by 300). Check price level 105. What changes?

> [!check]- Answer & Why
>
> 1. At 90, 95 and 100, AD is **800, 750, 700** and SRAS is **700, 750, 800**.
> 2. They cross at **price level 95, output 750**.
> 3. At 105, both equal **750**. Output is unchanged from part 2, but the price level now **rises** to 105.
>
> Both shifts reduce output, so that direction is certain. They push prices in opposite directions, so the price result depends on which shift is larger. **[Inference]** In this model, the spring 2020 price dip suggests the demand shift outweighed the supply shift at first.

#### Misconception repair 1

**"AD slopes down for the same reason demand for one product does."**

|  | Demand for coffee | Aggregate demand |
| --- | --- | --- |
| What rises | Coffee's price, other prices fixed | The average of all prices |
| Main escape | Buy tea instead | No cheaper domestic "everything else" |
| Income | Held fixed | Higher sales receipts are also someone's income |
| Why quantity falls | Mainly substitution and reduced buying power | Money holdings, interest rates, foreign trade |

You cannot get AD by adding up individual product demand curves, because each of those assumes other prices stay fixed.

#### Misconception repair 2

**"Output and prices must move in the same direction."**

This holds when **only AD** shifts. The 1973–75 episode breaks the rule: output fell while prices climbed. A booming economy can suggest that rising output and rising prices naturally go together, but that pattern describes one kind of shock.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A country's output falls while its price level jumps. A commentator says, "People simply stopped spending." Explain why this cannot be the whole story.

> [!check]- Answer & Why  
> Less spending shifts AD left. Along an unchanged SRAS, that lowers **both** output and the price level. A higher price level with lower output requires SRAS to have shifted left. Spending may also have fallen, but the supply shift must be large enough to push prices up overall.

> [!question] 2. A central bank and an oil market  
> In an oil-importing country, the central bank sharply raises its policy rate. At the same time, the world oil price falls by a third. Which curves move? What can you predict with certainty?

> [!check]- Answer & Why
>
> - The higher rate discourages borrowing and spending, so **AD shifts left**.
> - Cheaper oil lowers production costs, so **SRAS shifts right**.
> - The **price level falls** relative to what it would have been, since both shifts push it down.
> - **Output is ambiguous**, since AD pushes it down and SRAS pushes it up. You need the sizes of the shifts.

> [!question] 3. A tariff dispute  
> A country puts a tariff (a tax on imports) on steel that its manufacturers need. Its trading partner retaliates by taxing the country's exports. Assume lost export sales outweigh any new demand for home-made goods. Predict output and the price level.

> [!check]- Answer & Why
>
> - Costlier steel raises production costs, so **SRAS shifts left**.
> - Lost export orders reduce demand, so **AD shifts left**.
> - **Output falls**, because both shifts reduce it.
> - **The price level is ambiguous.** Higher costs push it up and weaker demand pushes it down.
>
> A tariff dispute is therefore not automatically one kind of shock. Trace each channel separately, then combine them.

### Retention Anchors

**Core primitives**

- **AD:** quantity of output demanded at each price level.
- **SRAS:** quantity produced at each price level while many costs are still fixed.
- **Demand shock:** shifts AD. **Supply shock:** shifts SRAS.

**Causal edges**

- Weaker spending → AD left → output down, price level down.
- Higher production costs → SRAS left → output down, price level up.
- Multiplier → enlarges the horizontal shift of AD; the price response changes how much output finally moves.

**Boundary conditions**

- These predictions are for the **short run**.
- With two shifts, one of output or price level is often ambiguous.
- The curves compare before and after. They do not tell you how long the change takes.

**Recall drill:** from a blank page, draw 1973, 2008 and 2020. Label the shifts, then mark what happens to output and prices.

**Next:** how government budgets can be used to move aggregate demand.

## Government Budgets as a Demand Lever

## Government Budgets as a Demand Lever

### Advance Organizer

**Where this fits:** You can trace how one change in spending ripples through the economy (the multiplier) and draw it as a shift in aggregate demand. This unit adds a major source of those shifts: the government's budget.

**The problem it solves:** A headline says "Deficit soars!" You need to know whether the government *decided* something or the economy *did* it, and whether the budget is pushing total demand up or dragging it down.

**Quick refreshers:**

- **Multiplier and paradox of thrift:** One person's spending is another's income, so a change in spending can add up to a larger change in total output, and everyone trying to save more can shrink total income.
- **Tubs and taps:** A flow (water through a tap, per year) changes a stock (water in the tub), so a yearly deficit is a flow that adds to the stock of government debt.

> [!question] Entry Prediction  
> The US government's budget year is called its *fiscal year*. Between fiscal 2007 and 2009, a period with a deep recession and a large new stimulus law, the federal deficit went from $161 billion to $1,413 billion.  
> [cbo](https://www.cbo.gov/sites/default/files/113th-congress-2013-2014/reports/43977_AutomaticStablilizers_one-column.pdf)  
> How much of that increase would have happened **with no new decision at all**?  
> (a) Almost none  
> (b) A substantial minority, roughly a quarter to a third  
> (c) All of it

> [!check]- Answer & Why  
> **(b).** The Congressional Budget Office (CBO), which analyzes the budget for the US Congress, estimated the part due to the economy's ups and downs. In 2007 that part *shrank* the deficit by $22 billion. In 2009 it *added* $350 billion. The swing is $22 + 350 = 372$ billion dollars, about 30% of the increase of 1,252 billion.  
> [cbo](https://www.cbo.gov/sites/default/files/113th-congress-2013-2014/reports/43977_AutomaticStablilizers_one-column.pdf)  
> The other 70% or so includes deliberate measures, but not only those. Other items, such as the cost of rescuing financial firms, sit there too. A wider deficit is a mixture, and you have to separate it.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: An island in recession, with no new law

A **budget deficit** is the amount by which government spending exceeds government revenue (mostly taxes) over a period. A **budget surplus** is the reverse.

The island of Sela has these rules already written into law:

- Tax revenue is 20% of GDP.
- The government **purchases** 170 of goods and services (roads, teachers' work).
- It pays 40 in unemployment and income support when GDP is at its potential of 1,000. These payments rise by 6 for every 50 that GDP falls below potential.

Payments like these, where the government gets no good or service in return, are called **transfers**. They are not part of government purchases in $C + I + G$. They affect demand when recipients spend them.

Now private spending slumps and GDP falls to 950.

|  | Normal year | Recession, no new law | Why it moved |
| --- | --- | --- | --- |
| GDP | 1,000 | 950 | Private spending fell |
| Revenue (20% of GDP) | 200 | 190 | Less income to tax |
| Purchases | 170 | 170 | Nobody changed them |
| Transfers | 40 | 46 | More people qualify |
| Total spending | 210 | 216 | $170 + 46$ |
| **Deficit** | **10** | **26** | $216 - 190$ |

The deficit more than doubled and **no one voted for anything**.

Look at what this did for households and firms. Their income before tax fell by 50. They also paid 10 less tax and received 6 more in transfers, so their income *after tax and transfers* fell by only 34. They therefore cut spending by less than they otherwise would.

This is an **automatic stabilizer**: a tax or payment that changes with the economy under existing rules and so softens the swing in demand.

#### Step 2: Now the government acts

A deliberate change to tax or spending rules is called **discretionary** (someone used their discretion):

- **Discretionary stimulus:** spend more or tax less, which raises demand.
- **Austerity:** spend less or tax more, usually to shrink a deficit, which lowers demand.

Sela considers changing purchases by 10 either way. For this example, *assume* that each 1 of purchases changes GDP by 1.5 in total, after all the ripple effects.

|  | No new law | Stimulus (+10) | Austerity (−10) |
| --- | --- | --- | --- |
| Purchases | 170 | 180 | 160 |
| GDP | 950 | 965 | 935 |
| Revenue | 190 | 193 | 187 |
| Transfers | 46 | 44.2 | 47.8 |
| **Deficit** | **26** | **31.2** | **20.8** |

Read the last row carefully:

- **Stimulus** of 10 widened the deficit by only 5.2, because higher GDP brought in more tax and reduced transfers.
- **Austerity** of 10 narrowed it by only 5.2, because lower GDP did the opposite.
- **Even after cutting**, the deficit (20.8) is about double the normal year's (10).

#### Step 3: Split the change into two parts

Use this two-step recipe, always comparing with the normal year:

1. **Cycle part:** Apply the *old* rules to the *new* GDP. How much did the deficit change?
2. **Choice part:** Compare the actual deficit with that figure.

|  | Total change from 10 | Cycle part | Choice part |
| --- | --- | --- | --- |
| No new law | +16 | +16 | 0 |
| Stimulus | +21.2 | +11.2 | +10 |
| Austerity | +10.8 | +20.8 | −10 |

In the austerity column, the government chose to cut by 10, yet the deficit still rose by 10.8, because the slump added 20.8.

#### The picture

```mermaid
flowchart TD
    S["Private spending falls"] --> Y["GDP drops below potential"]
    Y --> R["Tax revenue falls"]
    Y --> T["Transfers rise"]
    R --> D["Deficit widens: cycle part"]
    T --> D
    R --> H["After-tax income falls by less"]
    T --> H
    H -->|"cushions the drop"| Y
    L["New law: stimulus or austerity"] --> C["Deficit changes: choice part"]
    L --> A["Total demand pushed up or down"]
    A --> Y
```

#### The invariant rule

$$
\text{Deficit} = \text{Spending} - \text{Revenue}
$$

$$
\Delta\text{Deficit} = \Delta_{\text{cycle}} + \Delta_{\text{choice}} + \Delta_{\text{other}}
$$

Here $\Delta$ means "change in". "Other" covers things like one-off costs or a change in the interest the government pays on its debt. The island has none.

| Part | When it widens the deficit | When it narrows the deficit |
| --- | --- | --- |
| Cycle (automatic) | Slump: cushions the fall in demand | Boom: restrains the rise in demand |
| Choice (discretionary) | Stimulus: pushes demand up | Austerity: drags demand down |

> [!question] Faded Example: your turn  
> Another economy has potential GDP of 1,000. In a normal year, revenue is 250 (25% of GDP), purchases are 220 and transfers are 50, so the deficit is 20.
>
> A boom lifts GDP to 1,040. Transfers fall to 46. The government also passes a tax cut worth 18. GDP of 1,040 already includes all effects.
>
> 1. What would the deficit be under the old rules?
> 2. Find the cycle part and the choice part.
> 3. Is each part pushing demand up or holding it back?

> [!check]- Answer & Why
>
> 1. Revenue would be $0.25 \times 1040 = 260$. Spending would be $220 + 46 = 266$. The deficit would be **6**.
> 2. Cycle part: $6 - 20 = -14$. The actual deficit is $266 - (260 - 18) = 24$, so the choice part is $24 - 6 = +18$.
> 3. The automatic part is **restraining** demand, since people pay more tax and receive fewer transfers. The tax cut is **stimulus** added during a boom.
>
> The deficit only moved from 20 to 24. That small change hides a deliberate push of 18, largely offset in the accounts by the boom.

---

### First-Principles Mechanism & Misconceptions

#### Why the budget moves demand

- **Purchases** are spending on output, so they add to demand directly.
- **Transfers and tax cuts** raise after-tax income, and demand rises only when people spend some of it.

Suppose the marginal propensity to consume is 0.8. An extra 10 of purchases adds 10 in the first round. An extra 10 of transfers adds only $0.8 \times 10 = 8$, because 2 is saved. In this simple model, a unit of purchases therefore pushes harder than a unit of tax cut or transfer.

#### Seeing it on the demand and supply diagram

Earlier you drew episodes as shifts of aggregate demand (AD) against short-run aggregate supply (SRAS). The budget changes how far AD ends up shifting.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 345" width="100%" role="img" aria-label="Aggregate demand shifts with stabilizers and stimulus (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Aggregate demand shifts with stabilizers and stimulus (svg_diagram)</title>  
<line x1="60" y1="300" x2="500" y2="300" stroke="#888" stroke-width="1.5" />  
<line x1="60" y1="300" x2="60" y2="30" stroke="#888" stroke-width="1.5" />  
<line x1="90" y1="270" x2="450" y2="90" stroke="`#d97706`" stroke-width="2.5" />  
<text x="452" y="88" fill="`#d97706`">SRAS</text>  
<line x1="250" y1="73" x2="430" y2="217" stroke="`#2563eb`" stroke-width="2.5" />  
<text x="434" y="222" fill="`#2563eb`">AD normal</text>  
<line x1="200" y1="98" x2="380" y2="242" stroke="`#059669`" stroke-width="2.5" />  
<text x="384" y="248" fill="`#059669`">+ stimulus</text>  
<line x1="160" y1="118" x2="340" y2="262" stroke="`#7c3aed`" stroke-width="2" stroke-dasharray="8,4" />  
<text x="344" y="270" fill="`#7c3aed`">with stabilizers</text>  
<line x1="110" y1="143" x2="290" y2="287" stroke="`#dc2626`" stroke-width="2" stroke-dasharray="3,4" />  
<text x="294" y="292" fill="`#dc2626`">no stabilizers</text>  
<circle cx="340" cy="145" r="4" fill="`#2563eb`" />  
<circle cx="290" cy="170" r="4" fill="`#059669`" />  
<circle cx="250" cy="190" r="4" fill="`#7c3aed`" />  
<circle cx="200" cy="215" r="4" fill="`#dc2626`" />  
<line x1="340" y1="145" x2="340" y2="300" stroke="#888" stroke-dasharray="4,4" />  
<text x="340" y="316" text-anchor="middle" fill="#888">potential output</text>  
<text x="500" y="336" text-anchor="end" fill="#888">Real GDP</text>  
<text x="35" y="165" text-anchor="middle" transform="rotate(-90 35 165)" fill="#888">Price level</text>  
</svg>

*(svg_diagram) Positions are schematic. Read right to left: the slump without stabilizers is deepest, stabilizers soften it, and stimulus recovers more of the gap.*

#### Misconception 1: the wider deficit

> [!question] Predict  
> "The deficit widened during the recession, so the government must have chosen to spend more." Does the conclusion follow?

> [!check]- Answer & Why  
> **Refute:** No. Sela's deficit went from 10 to 26 with no new law. It was still wider than normal after a spending *cut*.
>
> **Repair:** Ask, "What would the deficit have been under the old rules?" Only the gap between that figure and the actual deficit, after setting aside "other" items, is evidence of choice.

#### Misconception 2: one economy, one direction

> [!question] Predict  
> A central bank has just raised its policy interest rate to restrain spending. Must the government's budget be restraining spending too?

> [!check]- Answer & Why  
> **Refute:** No. In September 2022 the Bank of England lifted its policy rate by half a percentage point, to 2.25%, while prices were rising fast. The next day the UK government unveiled tax cuts of about £45 billion, financed by borrowing. One lever leaned against demand and the other toward it. Parts of the package were soon reversed.  
> [bankofengland](https://www.bankofengland.co.uk/monetary-policy-summary-and-minutes/2022/september-2022?sf170719938=1)[aa](https://aa.com.tr/en/europe/uk-announces-49b-in-tax-cuts-sending-pound-crashing/2693488)  
> **Repair:** The government sets the budget and the central bank sets its policy rate. Judge each separately, then compare their likely strengths.

#### A car with two sets of pedals

<!-- tapestry-visual:start id=ch02.it06.v1 -->
![A cutaway car hitting a bump, with shock absorbers compressing and two people operating separate pedals in opposite ways.](Attachments/ch02_it06_v1.jpg)
*Shock absorbers work without a decision; each set of pedals is someone's choice.*
<!-- tapestry-visual:end id=ch02.it06.v1 -->

The bump is a demand shock, the shock absorbers are automatic stabilizers, and the two sets of pedals are the government and the central bank. **Where the analogy breaks:** pedals act almost at once with a predictable force. Budget and interest-rate changes work with delays and uncertain strength. Stabilizers also change the amount of spending itself, not just how rough the ride feels.

#### Boundary conditions

- **Cushion, not cure.** Stabilizers respond to a fall in income and replace only part of it (16 of the 50 on Sela).
- **The level is not the new push.** A deficit that stays large because of the same old rules adds no *new* stimulus compared with last year.
- **The split is an estimate.** It depends on judging potential output, which nobody observes directly.
- **The 1.5 is not a law of nature.** Saving, taxes, imports and the central bank's response all affect the real multiplier. IMF research on Europe in the early 2010s found that forecasters had generally assumed multipliers that were too small.
- **A government is not just a big household.** One family cutting its spending barely affects its own pay. A government cutting spending can shrink the national income it taxes. This does not mean it can borrow without limit.
- **Push or drag is not good or bad.** Stimulus supports demand but adds more to debt. Austerity slows the build-up of debt but costs demand in the near term.

---

### Contrasting Cases

| Case | What changed in the budget | Budget's effect on demand | Central bank |
| --- | --- | --- | --- |
| **US, 2009** | Stabilizers widened the deficit; a new law added tax cuts and spending | Cushion plus stimulus | Policy rate near zero: **same direction** |
| **UK, 2022** | Tax cuts announced | Stimulus | Raising its rate: **opposite** |
| **UK, 2010** | Spending cuts and tax rises announced | Austerity | Policy rate held at 0.5%, supporting demand: **opposite** |

**Look-alikes to separate:**

| Event | Looks like | Actually is | Why |
| --- | --- | --- | --- |
| Unemployment payments rise because more people lose jobs | New government generosity | **Automatic stabilizer** | Same rules, more people qualify |
| Lawmakers vote to pay benefits for extra months | Automatic stabilizer | **Discretionary stimulus** | The rule itself changed |
| Deficit shrinks as a boom lifts tax receipts | Austerity | **Automatic stabilizer** | Nobody chose to cut or raise anything |

The test is never the name of the program or the direction of the deficit. It is **whether the rule changed**.

---

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Without looking back, explain why a recession widens a deficit with no new law, and why this cushions demand.

> [!check]- Answer & Why  
> Lower incomes mean lower tax revenue, and more people qualify for transfers. Both widen the deficit. The same two changes leave households and firms with a smaller fall in after-tax income, so their spending falls by less. The wider deficit and the cushion are two sides of one set of payments.

> [!question] 2. Discrimination  
> Classify each as automatic or discretionary, and say whether it supports or restrains demand.
>
> - (a) Company tax receipts collapse as profits fall.
> - (b) Parliament votes a one-time cash payment to every household.
> - (c) Income tax receipts surge during a boom.
> - (d) The government raises sales tax during a slump to reduce its deficit.

> [!check]- Answer & Why
>
> - (a) **Automatic, supports.** Firms keep money they would have paid in tax under higher profits.
> - (b) **Discretionary, supports.** It needed a new decision, and it raises after-tax income.
> - (c) **Automatic, restrains.** Existing tax rules take more out as incomes rise.
> - (d) **Discretionary, restrains.** This is austerity. The deficit may still widen if the slump deepens enough.

> [!question] 3. Novel transfer  
> In Kestria's recession, the deficit rises from 3% to 6% of GDP. Analysts estimate it would have reached 8% under the old rules, and there are no "other" items. Meanwhile the central bank cuts its policy rate. A commentator says, "Both are stimulating. Look at that deficit." Evaluate the claim.

> [!check]- Answer & Why  
> Cycle part: $8 - 3 = +5$ percentage points. Choice part: $6 - 8 = -2$ percentage points. The government is pursuing **austerity**, even though the deficit doubled.
>
> So the claim is wrong about the budget. The stabilizers are still cushioning, but the new decisions drag demand down. The central bank's cut pushes the other way. You cannot tell which is stronger without estimates of their sizes.

> [!question] 4. Spiral link: draw the episode  
> Start from AD and SRAS. Private spending slumps, stabilizers operate, and then the government adopts austerity. What happens to AD at each stage, and to output and the price level? Then use the paradox of thrift to explain why the deficit may fall by less than the size of the cut.

> [!check]- Answer & Why  
> The slump shifts AD left. Stabilizers make that shift *smaller* than it would have been. Austerity then shifts AD further left. Along an upward-sloping SRAS, both output and the price level end up lower than without the cut.
>
> As with the paradox of thrift, one party's reduced spending is others' reduced income. Lower income means less tax revenue and more transfers, which claw back part of the saving.

---

### Retention Anchors

**Primitives**

- **Deficit:** spending minus revenue over a period (a flow that adds to debt).
- **Automatic stabilizer:** same rules, different economy.
- **Discretionary stimulus or austerity:** different rules.

**Causal edges**

- GDP falls → revenue falls and transfers rise → deficit widens and demand is cushioned.
- Stimulus → AD shifts right. Austerity → AD shifts left.
- Budget change → GDP changes → revenue and transfers change → the final deficit moves by a different amount from the initial measure.

**Refuted**

- ✗ "A wider deficit proves a choice to spend more." → ✓ First remove the cycle part.
- ✗ "The budget and the central bank push the same way." → ✓ Check each lever separately.

## Chapter 2 Synthesis: Spending, Income, and the Business Cycle

### Cross-Unit Mental Model Map

The chapter in one line: **something shifts spending or costs, the effect spreads, output and prices move, and the gap tells you where the economy stands.**

```mermaid
flowchart TD
    A["Asset price fall with heavy borrowing"] --> B["Losses and tighter credit"]
    B --> C["First cut in spending"]
    T["Many households try to save more"] --> C
    P["Budget rule change: stimulus or austerity"] --> D["Change in spending or disposable income"]
    C --> E["Spending is income"]
    D --> E
    E --> F["Multiplier rounds"]
    F --> G["AD shifts"]
    S["Change in production costs"] --> H["SRAS shifts"]
    G --> I["Actual output (GDP) and price level"]
    H --> I
    I --> J["Output gap: actual vs potential"]
    K["Potential output"] --> J
    J --> L["Unemployment relative to normal"]
    J --> M["Price rises speed up or slow down"]
    L --> N["More defaults if jobs are lost"]
    N --> B
    I --> O["Tax revenue and transfers change automatically"]
    O --> Q["Deficit changes"]
    O --> R["Demand is cushioned"]
    R --> F
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A:** Credit crunch **B:** Weak loan demand | Lenders restrict loans or make them much costlier | Borrowers want fewer loans | Treating any fall in lending as proof of a crunch |
| **A:** GDP spending **B:** Transfer, loan or resale | A new good or service is produced | Money or an existing item only changes hands | Counting pensions or used cars in GDP |
| **A:** MPC **B:** Multiplier | Asking how much of an **extra** peso is consumed | Asking how large the **total** income change is | Multiplying the first spending change by the MPC to get the total |
| **A:** One household saving **B:** Everyone trying to save | One family's choice has little effect on total income | Widespread cuts lower other people's incomes | Assuming what works for one works for all |
| **A:** GDP growth **B:** Output gap | Asking how fast output is changing | Asking where output stands relative to potential | "GDP rose, so slack must have shrunk" |
| **A:** AD shift **B:** SRAS shift | Spending changes at each price level | Production costs change | Missing the clue: in the short run, AD moves output and prices together, SRAS moves them apart |
| **A:** Automatic stabilizer **B:** Discretionary policy | The rules stay the same but the economy changes | Policymakers change the rules | Reading every wider deficit as a new spending choice |
| **A:** Deficit **B:** Debt | Measuring the shortfall over a period | Measuring the amount owed at a point in time | "The deficit fell, so the debt fell" |

### Interleaved Practice Set

Before solving each one, decide which tools it needs.

> [!question] Problem 1: The growing economy  
> In a closed economy this year (billions of pesos):
>
> - Households buy 600 of new goods and services (no homes).
> - Firms buy 150 of new equipment.
> - Government buys 200 of new goods and services.
> - Firms add 50 of unsold goods to inventories.
> - Used cars worth 80 are resold, with no dealer fees.
> - Government pays 40 in pensions.
>
> Potential output is 1,050.
>
> **(a)** Find GDP and the output gap.  
> **(b)** Next year, real GDP is 1,010 and potential grows by 2%. A minister says, "We're growing, so slack is disappearing." Is that right?

> [!check]- Answer & Why  
> **(a)** GDP = 600 + (150 + 50) + 200 = **1,000**.
>
> Inventories count as investment. The used cars and pensions are left out.
>
> Gap = (1,000 − 1,050) ÷ 1,050 ≈ **−4.8%**.
>
> **(b)** No. Potential is now 1,050 × 1.02 = 1,071.
>
> Gap = (1,010 − 1,071) ÷ 1,071 ≈ **−5.7%**.
>
> Output grew by 1%, but potential grew by 2%, so slack **increased**. Expect unemployment to tend to rise.

> [!question] Problem 2: The cancelled machines  
> A closed economy starts at its potential of 2,000 billion pesos. Banks suffer losses and restrict lending, so firms cancel 40 billion of equipment orders. The MPC is 0.75. There are no taxes, and there is no interest-rate response.
>
> **(a)** With steady prices and idle resources, what happens to GDP and the gap?  
> **(b)** Now suppose SRAS slopes upward. Does output fall by more, less, or the same? What happens to the price level?

> [!check]- Answer & Why  
> **(a)** Multiplier = 1 ÷ (1 − 0.75) = **4**.
>
> Change in GDP = 4 × (−40) = **−160**, so GDP is 1,840.
>
> Gap = −160 ÷ 2,000 = **−8%**.
>
> **(b)** AD shifts left by 160 **horizontally**. With an upward-sloping SRAS, output falls by **less than 160** and the price level falls. In an economy with ongoing inflation, this may appear as slower price rises.
>
> The multiplier tells you the size of the AD shift at a given price level. SRAS helps determine how much of that shift becomes lower output.

> [!question] Problem 3: The deficit argument  
> A government's deficit rises from 50 to 110 during a downturn. Under unchanged rules, revenue fell by 35 and transfers rose by 10. A newly approved road program added 15.
>
> **(a)** A critic says, "The government chose to spend 60 more." Evaluate this.  
> **(b)** Another proposes cutting spending by 45 to reverse the cyclical part. Will the deficit fall by exactly 45?

> [!check]- Answer & Why  
> **(a)** The claim is wrong. Of the 60 increase, **45 is automatic** (35 + 10) and **15 is discretionary**.
>
> **(b)** Probably not. The cut shifts AD left. If nothing offsets it, GDP falls, which reduces revenue and raises transfers. The deficit therefore falls by **less than 45**.
>
> The cut would also work against the cushion that the automatic stabilizers are providing.

> [!question] Problem 4: The "improving" job market  
> Households all try to save more, and firms respond to weak sales by cutting investment. At first there are 90 employed and 10 unemployed. Later there are 88 employed and 12 unemployed. Then 4 of the unemployed stop looking.
>
> **(a)** Calculate the unemployment rate at all three points. Did the last change show recovery?  
> **(b)** Why might total saving fail to rise?

> [!check]- Answer & Why  
> **(a)**
>
> - Start: 10 ÷ 100 = **10%**
> - Later: 12 ÷ 100 = **12%**
> - After 4 stop looking: 8 ÷ 96 ≈ **8.3%**
>
> The last fall is **not** a recovery. Employment is still 88. The rate fell because people left the labor force.
>
> **(b)** One person's spending is another's income. Widespread cuts lower income, and weaker sales can reduce investment. In this closed economy, total saving matches total investment, so lower investment means **lower total saving**, despite everyone's effort to save more.

### Novel Transfer Challenge

> [!question] After the typhoon  
> A closed island economy is producing at its potential of 500. A typhoon destroys power plants and factories. Economists estimate that potential falls to 450, while actual GDP falls to 470. The government then considers a large program of cash payments to households.
>
> A newspaper says: "GDP is down 6%, so there is plenty of slack. Spend freely."
>
> **(a)** Is there slack?  
> **(b)** Using AD and SRAS, what would the cash payments do to output and prices, compared with just after the typhoon?  
> **(c)** What would happen to the deficit?  
> **(d)** What single fact, if different, would reverse your answer to (a)?

> [!check]- Answer & Why  
> **(a)** No. Gap = (470 − 450) ÷ 450 ≈ **+4.4%**. Output is lower than before, but it is **above** what is now sustainable. The newspaper compared today's GDP with the old level instead of with current potential.
>
> **(b)** The typhoon shifts SRAS left, so output falls and the price level rises. The payments then shift AD right. Compared with just after the typhoon, output rises somewhat in the short run and the price level rises further. With little spare capacity, expect much of the effect to show up in prices, and the full multiplier should not be assumed.
>
> Compared with **before** the typhoon, the price level is higher, but the direction of output from two opposing shifts is generally ambiguous. Here the starting data show a fall, and the final level depends on how large the AD shift is.
>
> **(c)** Lower GDP reduces revenue and may raise transfers under existing rules. The new payments add a discretionary part. The deficit would likely widen for both reasons.
>
> **(d)** The estimate of **potential**. If potential were still 500, the gap would be −6%, indicating substantial slack.
>
> **Policy nuance:** a positive gap does not mean the government should do nothing. Targeted help may protect people in severe need, and repairs can restore potential. But both use resources now, so their price effects and financing matter. Potential is also an estimate and can be wrong.

**Four questions to carry into any new episode:**

1. What moved first: spending, credit or costs?
2. How does the effect spread?
3. Where is actual output relative to potential, and which way is the gap moving?
4. Which budget changes are automatic, and which were chosen?


# Inflation: Diagnosing a Price Shock

## The Basket Behind the Headline (2021–22)

## The Basket Behind the Headline (2021–22)

### Advance Organizer

In June 2022, US consumer prices were 9.1 percent higher than a year earlier, the biggest such rise since late 1981. That single number summarizes a huge number of prices that moved very differently. [mn](https://mn.gov/deed/newscenter/publications/review/july-2022/consumer-price-index.jsp)

**Goal.** You will build a small price index, turn it into an inflation rate, and explain why two official measures of inflation can disagree.

**Refresher (What Money Buys).** A price index rescales a cost so that the base period equals 100, which makes later costs easy to compare with it.

**Use this procedure when** someone reports "inflation was X%" and you need to know what rose, by how much, and how much each part matters.

> [!question] Entry Prediction  
> A household buys the same four things every month. (All figures in this basket are invented for practice.)
>
| Item | Cost last year | Cost this year | Price change |
| --- | --- | --- | --- |
| Bread | $100 | $110 | +10% |
| Gasoline | $100 | $130 | +30% |
| Rent | $600 | $630 | +5% |
| Phone plans | $200 | $196 | −2% |
>
> How much more expensive did this household's month become? Commit to a number before opening the answer.

> [!check]- Answer & Why  
> **6.6%.** The month cost $1,000 and now costs $1,066.
>
> A tempting shortcut is to average the four price changes: $(10+30+5-2)/4 = 10.75\%$. That treats gasoline as being as important as rent, although the household spends six times as much on rent.

### Conceptual Why + Worked Example

#### Three terms

- The **consumer price index (CPI)** tracks the cost of a representative set of goods and services that households buy. That set is called the **basket**.
- The **inflation rate** is the percent change in a price index over a stated period, often 12 months.
- A group's **weight** is its share of the basket's total cost in the starting period.

The key move is to **hold quantities fixed**: the same loaves, gallons and months of rent in both years. Then any change in the total cost comes from prices, not from buying more or less.

<!-- tapestry-visual:start id=ch03.it01.v1 -->
![A shopping basket with a large apartment model for rent, medium phones, and small bread and gasoline can, each tagged with last year's and this year's cost. A dashed line around rent and phones marks the core basket, with bread and gasoline set aside.](Attachments/ch03_it01_v1.jpg)
*Bigger objects take a bigger share of the budget. All items give headline inflation; the items inside the dashed line give core inflation.*
<!-- tapestry-visual:end id=ch03.it01.v1 -->

In the picture, **Rent $600 → $630** takes up most of the basket, so even a modest rise there matters a lot. (Rent cannot literally sit in a shopping basket. "Basket" means everything the household pays for, services included.)

#### Worked example: from basket to index to inflation

**Step 1. Add up each year's cost.** *Why: the household pays the total, not an average price tag.*

$$
\text{Last year} = 100+100+600+200 = \$1{,}000
$$

$$
\text{This year} = 110+130+630+196 = \$1{,}066
$$

**Step 2. Build the index, with last year as the base.** *Why: this turns dollars into a scale on which the starting point is 100.*

$$
\text{CPI this year} = \frac{1{,}066}{1{,}000}\times 100 = 106.6
$$

**Step 3. Take the percent change.** *Why: inflation is the change in the index relative to where it started.*

$$
\text{Inflation} = \frac{106.6-100}{100} = 6.6\%
$$

#### The same answer, taken apart

**Step 4. Multiply each weight by that item's price change.** The result is the item's **contribution**, measured in percentage points of total inflation.

| Item | Weight | Price change | Contribution (points) |
| --- | --- | --- | --- |
| Bread | 0.10 | +10% | +1.0 |
| Gasoline | 0.10 | +30% | +3.0 |
| Rent | 0.60 | +5% | +3.0 |
| Phone plans | 0.20 | −2% | −0.4 |
| **All items** | **1.00** |  | **+6.6** |

*Why this works:* each item's extra dollars, divided by the old total, can be split into two factors.

$$
\frac{\text{item's extra dollars}}{\text{old total}} = \underbrace{\frac{\text{item's old cost}}{\text{old total}}}_{\text{weight}} \times \underbrace{\frac{\text{item's extra dollars}}{\text{item's old cost}}}_{\text{price change}}
$$

Notice two things. Prices did **not** all rise equally, and one fell, yet there was still inflation. Also, gasoline and rent contributed the same amount for different reasons: a large price jump on a small share, and a small jump on a large share.

#### Headline versus core

- **Headline inflation** uses the whole basket. Here it is 6.6%.
- **Core inflation** leaves out food and energy, whose prices often swing sharply. It helps you see whether price rises extend beyond those two groups.

**Step 5. Remove bread and gasoline, then recompute on what remains.**

$$
\text{Core} = \frac{(630+196)-(600+200)}{600+200} = \frac{26}{800} = 3.25\%
$$

Using contributions gives the same result: $(3.0-0.4)/0.80 = 3.25\%$. *Why divide by 0.80:* rent and phones are only 80% of the original basket, so their weights must be rescaled to add to 100%.

```mermaid
flowchart TD
    A["Fixed basket: same quantities in both periods"] --> B["Weight: each group's share of starting cost"]
    A --> C["Price change of each group"]
    B --> D["Contribution = weight × price change"]
    C --> D
    D --> E["Add all groups: headline inflation"]
    D --> F["Keep all groups except food and energy"]
    F --> G["Add, then divide by remaining weight: core inflation"]
```

### Faded Example

Now use real US figures. For the 12 months to June 2022, food prices rose 10.4% and the index without food and energy rose 5.9%, while energy rose 41.6%. [mn](https://mn.gov/deed/newscenter/publications/review/july-2022/consumer-price-index.jsp)[bls](https://www.bls.gov/beta/nextgen/cpi/consumer-price-index-2023-09-13.htm)

For weights, use the December 2021 values from the Bureau of Labor Statistics (BLS), which publishes the US CPI and calls these shares "relative importance": food 13.4% and everything except food and energy 79.3%, with energy at 7.3%. [bls](https://www.bls.gov/opub/ted/2022/consumer-prices-up-7-5-percent-over-year-ended-january-2022.htm)[files.hawaii.gov](https://files.hawaii.gov/dbedt/economic/databook/2022-individual/14/140722.pdf)

> [!question] Fill the missing steps
>
| Group | Weight | Price change | Contribution (points) |
| --- | --- | --- | --- |
| Food | 0.134 | 10.4% | $0.134 \times 10.4 = 1.39$ |
| Energy | 0.073 | 41.6% | **(a)** |
| All else (core) | 0.793 | 5.9% | **(b)** |
>
> **(c)** What is headline inflation?  
> **(d)** Food and energy make up what share of the basket, and what share of the inflation?

> [!check]- Answer & Why  
> **(a)** $0.073 \times 41.6 = 3.04$ points.
>
> **(b)** $0.793 \times 5.9 = 4.68$ points.
>
> **(c)** $1.39 + 3.04 + 4.68 = 9.11\%$, which matches the published 9.1%.
>
> **(d)** They are $13.4 + 7.3 = 20.7\%$ of the basket but supplied $(1.39+3.04)/9.11 \approx 49\%$ of the inflation. Their prices rose much faster than the rest, so headline (9.1%) sat far above core (5.9%).
>
> Core at 5.9% was still high, so the price rises were not confined to food and energy.
>
> This is a close reconstruction rather than the official method, which combines many detailed price series and updates each group's share as prices move.

### Falling inflation is not falling prices

A year later, in the 12 months to June 2023, headline inflation was 3.0% and core was 4.8%, with energy down 16.7% and food up 5.7%. Headline had moved from well above core to well below it. [bls](https://www.bls.gov/news.release/archives/cpi_07122023.htm)

Did the basket get cheaper overall? Compare the **level** of the index with its **rate of change**, as in Reading a Graph Without Fooling Yourself.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 440" role="img" aria-label="Two charts: the US price index level rises while the 12-month inflation rate rises and then falls" style="max-width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>US CPI level versus inflation rate, June 2021 to June 2023 (svg_diagram)</title>  
<text x="20" y="18" fill="currentColor" font-weight="bold">LEVEL: CPI index (axis starts at 260, not zero) (svg_diagram)</text>  
<g stroke="#888" stroke-opacity="0.35"><line x1="60" y1="180" x2="620" y2="180" /><line x1="60" y1="120" x2="620" y2="120" /><line x1="60" y1="60" x2="620" y2="60" /><line x1="60" y1="400" x2="620" y2="400" /><line x1="60" y1="325" x2="620" y2="325" /><line x1="60" y1="250" x2="620" y2="250" /></g>  
<g fill="currentColor" text-anchor="end"><text x="52" y="184">260</text><text x="52" y="124">280</text><text x="52" y="64">300</text><text x="52" y="404">0%</text><text x="52" y="329">5%</text><text x="52" y="254">10%</text></g>  
<polyline points="90,145 215,124 340,71 465,70 590,45" fill="none" stroke="`#2f7ed8`" stroke-width="3" />  
<g fill="`#2f7ed8`"><circle cx="90" cy="145" r="4" /><circle cx="215" cy="124" r="4" /><circle cx="340" cy="71" r="4" /><circle cx="465" cy="70" r="4" /><circle cx="590" cy="45" r="4" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="90" y="165">271.7</text><text x="215" y="144">278.8</text><text x="340" y="93">296.3</text><text x="465" y="92">296.8</text><text x="590" y="35">305.1</text></g>  
<text x="20" y="225" fill="currentColor" font-weight="bold">RATE: inflation over the previous 12 months</text>  
<polyline points="90,319 215,295 340,264 465,303 590,355" fill="none" stroke="`#d9702b`" stroke-width="3" />  
<g fill="`#d9702b`"><circle cx="90" cy="319" r="4" /><circle cx="215" cy="295" r="4" /><circle cx="340" cy="264" r="4" /><circle cx="465" cy="303" r="4" /><circle cx="590" cy="355" r="4" /></g>  
<g fill="currentColor" text-anchor="middle"><text x="90" y="309">5.4%</text><text x="215" y="285">7.0%</text><text x="340" y="254">9.1%</text><text x="465" y="293">6.5%</text><text x="590" y="345">3.0%</text></g>  
<g fill="currentColor" text-anchor="middle"><text x="90" y="425">Jun 2021</text><text x="215" y="425">Dec 2021</text><text x="340" y="425">Jun 2022</text><text x="465" y="425">Dec 2022</text><text x="590" y="425">Jun 2023</text></g>  
</svg>

The chart shows every sixth month only. The index was 296.311 in June 2022 and 305.109 in June 2023. The rate fell by 6.1 percentage points while the level **rose** 3.0%. Falling but positive inflation means prices are still rising, only more slowly. A falling price level requires an inflation rate **below zero**. [bls](https://www.bls.gov/news.release/archives/cpi_07132022.pdf)[bls](https://www.bls.gov/news.release/archives/cpi_07122023.pdf)

### Boundary Conditions & Failure Modes

| Where it can break | What goes wrong | What to do |
| --- | --- | --- |
| Households switch what they buy | A fixed basket misses the savings from switching to cheaper substitutes, so it can overstate the added cost of living | Treat a fixed-basket figure as the cost of the *old* shopping pattern |
| Your spending differs from the average | A long-distance driver gives gasoline more weight than the national basket does | Recompute with that household's weights |
| Weights come from the wrong date | Shares drift as prices move, so contributions come out wrong | Use shares from the start of the comparison period |
| Core is read as "true inflation" | Households still pay for food and energy, and their price rises can last | Report headline and core together |
| Definitions differ | Statistical agencies do not all exclude the same items from core | Check what was removed before comparing countries |

The weights problem is large enough to see. Applying December 2022 weights (food 0.135, energy 0.069, core 0.795) to the June 2023 changes gives about 3.4%, not the published 3.0%. [Inference] The main reason is that energy took a larger share of spending in June 2022, the start of that comparison, than in December 2022, so its price fall counted for more.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem: build it yourself  
> A basket's costs are below (invented figures).
>
| Group | Year 0 | Year 1 | Year 2 |
| --- | --- | --- | --- |
| Food | $300 | $324 |  |
| Energy | $100 | $90 |  |
| Everything else | $600 | $636 |  |
| **Total** | **$1,000** | **$1,050** | **$1,071** |
>
> 1. Find the CPI for Years 1 and 2, with Year 0 = 100.
> 2. Find headline and core inflation for Year 1. Why do they differ?
> 3. Find headline inflation for Year 2. Did prices fall?

> [!check]- Answer & Why
>
> 1. CPI is **105.0** in Year 1 and **107.1** in Year 2, because each total is divided by the Year 0 total of $1,000.
> 2. Headline is **5.0%**. Core is $(636-600)/600 = $ **6.0%**. Core is *higher* because energy got 10% cheaper, pulling the all-items figure down. Food rose 8%, but its +2.4 points and energy's −1.0 point together add 1.4 points on 40% of the basket, or 3.5% for that pair, which is below core's 6%.
> 3. $(107.1-105.0)/105.0 = $ **2.0%**. Prices did not fall: the index rose again, just more slowly. Dividing by 105, not 100, measures the change from the start of Year 2.

> [!question] Transfer: check a minister's claim  
> In the country of Veloria, headline inflation was 8% last year and 3% this year. Core inflation was 6% this year. Food and energy were 25% of the basket at the start of this year. A minister says, "Prices are coming down, and price pressure has gone."
>
> 1. What happened to food and energy prices, as a group, this year?
> 2. If the index was 100 two years ago, what is it now?
> 3. Evaluate both halves of the claim.

> [!check]- Answer & Why
>
> 1. Let $x$ be the food-and-energy price change. Headline is the weighted sum:
>
>    $$
>    3 = 0.25x + 0.75(6) \;\Rightarrow\; 0.25x = -1.5 \;\Rightarrow\; x = -6\%
>    $$
> 2. $100 \times 1.08 \times 1.03 = 111.24$. The second year's 3% applies to the already higher level.
> 3. **"Prices are coming down" is wrong** for the basket as a whole: it got 3% more expensive. It is true of food and energy as a group. **"Price pressure has gone" is not supported:** the rest of the basket still rose 6%. The low headline figure depends on a fall in food and energy, which may not repeat. If they simply stopped falling (0% change) while the rest kept rising 6%, and with unchanged weights, headline would be $0.75 \times 6 = 4.5\%$.

### Retention Anchors

**Decision triggers**

- You see "inflation was X%": ask *over what period, and headline or core?*
- You see several price changes: **weight them** before adding.
- You see headline and core apart: look at food and energy, both their price changes and their weights.

**Invariants**

- Index = (cost of fixed basket now ÷ base cost) × 100.
- Inflation = percent change in the index.
- Headline = sum of all (weight × price change).
- Core = the same sum without food and energy, divided by the remaining weight.

**Common error traps**

- Averaging price changes without weights.
- "Inflation fell, so prices fell."
- "Inflation is 6%, so everything rose 6%."
- Assuming core is always below headline.

This procedure tells you **what** moved and by how much. It does not yet tell you **why** prices rose, which is where the next unit begins, with the 1960s boom.

## The 1960s Boom: Demand-Pull and the Phillips Curve

## The 1960s Boom: Demand-Pull and the Phillips Curve

### Advance Organizer

You can already measure inflation with the Consumer Price Index (CPI), the price of a typical household basket, and you can separate headline from core. You can also draw **aggregate demand** (total spending at each price level) against **short-run aggregate supply** (what firms will produce at each price level while many wages and other costs are still fixed).

This unit joins the two. It answers one diagnostic question: **when spending surges, what happens to inflation and unemployment?**

| Step in the course | Question |
| --- | --- |
| Drawing the episodes | Which curve moved? |
| The basket behind the headline | How fast are prices rising? |
| **This unit** | **What does a spending boom do to inflation and jobs?** |
| Next unit | What about the oil shocks of 1973 and 1979? |

> [!question] Entry Prediction  
> It is 1964 in the United States. Unemployment is 5.2% and inflation is 1.3%. The government has just passed a large income-tax cut, and from 1965 it will also spend heavily on the Vietnam War and new social programmes.
>
> By 1969, will unemployment be higher or lower? Will inflation be higher or lower? Write down both directions and one reason.

> [!check]- Answer & Why  
> Unemployment fell to **3.5%** and inflation rose to **5.5%**.
>
> Households kept more of their pay and the government bought more, so total spending rose. Firms hired to meet the orders, which lowered unemployment. As spare workers and machines became scarce, prices rose faster.
>
> If you predicted that only one of the two would change, keep that in mind. The point of this unit is that one spending surge moves both.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One furniture workshop

Picture a furniture maker when orders start rising.

- **At first**, she has idle saws and can easily hire people who are out of work. She produces more tables at about the same price.
- **Later**, every business in town is hiring. To get workers she pays overtime and higher wages. Her suppliers are stretched too. She raises prices, and customers still buy.

Now imagine this happening across the whole economy at once. Early in a boom, extra spending mostly buys **more output**. Late in a boom, more of it turns into **higher prices**.

#### Step 2: The episode in numbers

| Year | Unemployment rate | CPI inflation |
| --- | --- | --- |
| 1961 | 6.7% | 1.0% |
| 1962 | 5.5% | 1.0% |
| 1963 | 5.7% | 1.3% |
| 1964 | 5.2% | 1.3% |
| 1965 | 4.5% | 1.6% |
| 1966 | 3.8% | 2.9% |
| 1967 | 3.8% | 3.1% |
| 1968 | 3.6% | 4.2% |
| 1969 | 3.5% | 5.5% |

*US annual averages, Bureau of Labor Statistics figures, rounded.*

Plot each year as one dot, with unemployment across and inflation up:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" width="100%" role="img" aria-label="US unemployment and inflation, 1961 to 1969, showing inflation rising as unemployment falls">  
<title>US 1961-1969: unemployment versus inflation (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="400" fill="`#ffffff`" />  
<text x="320" y="22" font-size="15" text-anchor="middle" fill="#111">US 1961–1969 (svg_diagram)</text>  
<path d="M70 40 V340 H610" stroke="#333" stroke-width="1.5" fill="none" />  
<g font-size="12" fill="#333" text-anchor="middle">  
<text x="70" y="358">3%</text><text x="205" y="358">4%</text><text x="340" y="358">5%</text><text x="475" y="358">6%</text><text x="610" y="358">7%</text>  
<text x="340" y="385">Unemployment rate</text>  
<text x="52" y="344">0%</text><text x="52" y="244">2%</text><text x="52" y="144">4%</text><text x="52" y="44">6%</text>  
<text x="20" y="190" transform="rotate(-90 20 190)">CPI inflation</text>  
</g>  
<polyline points="569.5,290 407.5,290 434.5,275 367,275 272.5,260 178,195 178,185 151,130 137.5,65" fill="none" stroke="`#9bb8d3`" stroke-width="2" />  
<g fill="`#1f5f99`">  
<circle cx="569.5" cy="290" r="5" /><circle cx="407.5" cy="290" r="5" /><circle cx="434.5" cy="275" r="5" /><circle cx="367" cy="275" r="5" /><circle cx="272.5" cy="260" r="5" /><circle cx="178" cy="195" r="5" /><circle cx="178" cy="185" r="5" /><circle cx="151" cy="130" r="5" /><circle cx="137.5" cy="65" r="5" />  
</g>  
<g font-size="12" fill="#111">  
<text x="555" y="278">1961</text><text x="392" y="308">1962</text><text x="434" y="262">1963</text><text x="350" y="262">1964</text><text x="260" y="247">1965</text><text x="188" y="207">1966</text><text x="188" y="182">1967</text><text x="162" y="132">1968</text><text x="148" y="68">1969</text>  
</g>  
</svg>

The dots run from the **lower right** (many people out of work, low inflation) to the **upper left** (few out of work, high inflation). The path is not perfectly smooth, but the direction is clear.

This kind of inflation has a name. **Demand-pull inflation** is inflation that happens because total spending grows faster than the economy's ability to produce. Buyers "pull" prices up.

#### Step 3: Connect it to the diagram you know

A quick reminder about **potential output**, written $Y^*$: it is what the economy can produce at a sustainable pace. It is not a hard physical ceiling, so firms can exceed it for a while through overtime and by running equipment harder. The **output gap** compares actual output $Y$ with it:

$$
\text{Output gap}=\frac{Y-Y^*}{Y^*}\times 100\%
$$

Below, the left panel is your aggregate demand and supply diagram. Demand shifts right, and the economy moves from point A to point B. The right panel shows **the same two points** in terms of unemployment and inflation.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="A rightward shift of aggregate demand from A to B matches a movement up and left along the Phillips curve">  
<title>Demand shift and Phillips curve movement (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="300" fill="`#ffffff`" />  
<g font-size="13" fill="#111" text-anchor="middle">  
<text x="170" y="20">Demand and supply (svg_diagram)</text>  
<text x="505" y="20">Short-run Phillips curve (svg_diagram)</text>  
<text x="170" y="285">Real output</text>  
<text x="505" y="285">Unemployment rate</text>  
<text x="22" y="145" transform="rotate(-90 22 145)">Price level</text>  
<text x="368" y="145" transform="rotate(-90 368 145)">Inflation rate</text>  
</g>  
<path d="M45 40 V250 H300 M385 40 V250 H625" stroke="#333" stroke-width="1.5" fill="none" />  
<path d="M60 230 L270 70" stroke="`#2e7d32`" stroke-width="2.5" />  
<path d="M70 108 L200 238" stroke="`#1f5f99`" stroke-width="2.5" />  
<path d="M120 52 L270 202" stroke="`#c0392b`" stroke-width="2.5" />  
<path d="M165 40 V250 M474 40 V250" stroke="#777" stroke-width="1.5" stroke-dasharray="5 4" />  
<path d="M410 55 Q440 200 610 228" stroke="`#6a3d9a`" stroke-width="2.5" fill="none" />  
<circle cx="135" cy="173" r="5" fill="#111" /><circle cx="195" cy="127" r="5" fill="#111" />  
<circle cx="508" cy="194" r="5" fill="#111" /><circle cx="441" cy="131" r="5" fill="#111" />  
<path d="M505 180 Q478 165 456 138" stroke="`#c0392b`" stroke-width="2" fill="none" />  
<path d="M453 133 L456 145 L464 138 Z" fill="`#c0392b`" />  
<g font-size="12" fill="#111">  
<text x="120" y="177">A</text><text x="204" y="125">B</text><text x="274" y="68">SRAS</text><text x="202" y="244">AD1</text><text x="272" y="208">AD2</text><text x="169" y="46">Y*</text>  
<text x="515" y="190">A</text><text x="426" y="134">B</text><text x="478" y="46">unemployment</text><text x="478" y="60">when Y = Y*</text>  
</g>  
</svg>

**Why can a price *level* on the left become an inflation *rate* on the right?** Last year's price level is already fixed. So the higher this year's price level ends up, the faster prices have risen since last year.

**Why does the picture flip?** More output needs more workers, so unemployment falls. Being to the **right** of $Y^*$ on the left panel means being to the **left** on the right panel.

The purple line is the **short-run Phillips curve**: the downward-sloping relationship between unemployment and inflation **when demand changes and supply conditions stay the same**. "Short run" means the period in which many wages and other costs have not yet adjusted.

The name comes from the economist A. W. Phillips, who in 1958 documented a similar pattern between unemployment and *wage* growth in Britain.

#### Step 4: The invariant rule

| Demand moves | Output gap | Unemployment | Inflation | On the Phillips curve |
| --- | --- | --- | --- | --- |
| Right (more spending) | rises | falls | rises | move **up and left** |
| Left (less spending) | falls | rises | falls | move **down and right** |

"Rises" and "falls" mean *compared with what would otherwise have happened*, with supply conditions unchanged.

```mermaid
flowchart LR
  S["Tax cut, more government purchases, or new borrowing to spend"] --> AD["Aggregate demand shifts right"]
  AD --> Y["Output rises relative to potential"]
  AD --> P["Prices rise faster"]
  Y --> U["Unemployment falls"]
  U --> PC["Move up and left along the short-run Phillips curve"]
  P --> PC
```

#### Worked example (complete)

**Situation.** In the imaginary country of Veldra, potential output is $500 billion and actual output is $490 billion. Unemployment is 6%. In this economy, unemployment would be 5% if output were at potential. The price level was 100 last year and is on course to be 102 this year. The government now raises its purchases by $8 billion, and the spending multiplier is 2.

**1. Find the starting gap.**

$$
\frac{490-500}{500}\times100\%=-2\%
$$

*Why first:* the gap tells you how much spare capacity is available.

**2. Identify what moves.** Aggregate demand shifts right by $2 \times 8 = 16$ billion dollars at the old price level.

*Why:* government purchases are spending, and the multiplier adds the further rounds of household spending.

**3. Split the effect between output and prices.** Suppose the supply curve implies that output rises by $15 billion to $505 billion, and the price level reaches 104 instead of 102.

*Why output rises by less than $16 billion:* the supply curve slopes upward, so higher prices trim some of the extra purchases.

**4. Find the new gap and unemployment.**

$$
\frac{505-500}{500}\times100\%=+1\%
$$

Unemployment falls from 6% to, say, 4.5%. *Why:* producing more takes more workers.

**5. Read the Phillips curve.** Inflation is now 4% instead of 2%, and unemployment is 4.5% instead of 6%. This is a movement up and left: **demand-pull inflation**.

#### Faded example (your turn)

> [!question] Complete steps 2 to 4  
> Banks in another economy greatly expand lending for home building and renovation. Each new loan creates a new deposit, which the borrower spends.
>
> Potential output is $800 billion. Before the boom, output was $800 billion, unemployment 5%, and the price level was on course to go from 200 to 206. With the boom, output reaches $816 billion, the price level reaches 210, and unemployment is 4%.
>
> 1. *(Done)* Starting gap: $(800-800)/800 = 0\%$.
> 2. Which curve moves, and which way?
> 3. What is the new output gap?
> 4. What is inflation with and without the boom, and which way does the economy move on the Phillips curve?

> [!check]- Answer & Why  
> 2. **Aggregate demand shifts right.** Banks are not simply passing along existing deposits. Lending creates new deposit money, and spending it adds to total demand.  
> 3. $(816-800)/800\times100\% = \mathbf{+2\%}$. The economy is producing above its sustainable pace.  
> 4. Without the boom, $(206-200)/200 = \mathbf{3\%}$. With it, $(210-200)/200 = \mathbf{5\%}$. Inflation is higher and unemployment lower, so the economy moves **up and left**.
>
> The source of the spending differs from the 1960s, but the diagnosis is the same.

### First-Principles Mechanism & Misconceptions

#### Why the trade-off exists

The short-run curve rests on a **timing gap**. When demand rises, many selling prices can change quickly, but many wages, rents and supply contracts are fixed for months or years. For a while, selling more at higher prices is very profitable, so firms expand and hire.

**Boundary conditions:**

- **Supply conditions must be unchanged.** A change in costs or productive capacity can move the whole curve.
- **The slope is not constant.** With lots of spare capacity, extra demand may barely raise inflation. Near full stretch, it may raise it sharply. That is why the curve above bends.
- **It gives a direction, not an exact number.** The steepness differs across countries and decades.

#### The tempting mistake

> [!question] Predict  
> It is late 1969. An adviser says: "The data give us a menu. We can have 3.5% unemployment if we accept about 5.5% inflation. So let's accept it and keep unemployment at 3.5% permanently."
>
> Will this work? Give a reason based on the timing gap.

> [!check]- Answer & Why  
> **Not on the strength of this curve.** The low unemployment depended partly on wages and contracts lagging behind prices. Contracts expire. When they are rewritten to make up for higher prices, firms' costs rise, and the extra production is no longer as profitable. Short-run aggregate supply shifts left.
>
> With demand unchanged by anything further, output then drifts back toward potential and unemployment rises again, while the price level ends up higher.

**Refute with evidence.** In 1970 unemployment rose to **4.9%**, yet inflation was **5.7%**, slightly *higher* than in 1969. If 1960s points formed a permanent menu, higher unemployment should have come with lower inflation. One year cannot settle the question alone, but it shows the pair leaving the 1960s path.

Some economists had warned of this. Paul Samuelson and Robert Solow, who presented a US version of the curve in 1960 as a "menu", cautioned that it could shift over time. Milton Friedman and Edmund Phelps argued in the late 1960s that the trade-off would not last.

**Repair.**

| Faulty idea | Better idea |
| --- | --- |
| Each unemployment rate has a fixed inflation price forever | The trade-off holds for a while, with supply conditions unchanged |
| Demand policy can hold output above potential at a steady cost | The forces that made the boom profitable fade as costs adjust |
| The curve is a law | The curve is a pattern that can move |

### Contrasting Cases

|  | US 1964–69 | US 2008–09 | Imaginary: severe drought |
| --- | --- | --- | --- |
| What happened | Tax cut and higher government spending | Financial crisis and a collapse in spending | Harvest fails |
| Which curve mainly moved | Demand, right | Demand, left | Supply, left |
| Unemployment | 5.2% → 3.5% | 5.8% → 9.3% (2008 to 2009) | rises |
| Inflation | 1.3% → 5.5% | 3.8% → −0.4% (2008 to 2009) | rises |
| Diagnosis | Demand-pull inflation | Movement down and right | **Not** demand-pull |

Two cautions help you discriminate:

- **2008–09 was not a pure experiment.** Large swings in oil prices also affected CPI inflation. Checking core inflation helps separate them.
- **Rising inflation alone does not prove a demand boom.** Look at the second clue. Demand pushes inflation and unemployment in **opposite** directions. A harmful supply shock pushes them in the **same** direction.

**Another non-example:** concert tickets double in price because one singer is popular, while other prices are stable. That is one market's demand rising, not economy-wide inflation.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, write the causal chain from "government increases purchases" to "movement along the short-run Phillips curve". Say why the timing of wage contracts matters.

> [!check]- Answer & Why  
> Purchases rise → multiplier adds further spending → aggregate demand shifts right → output rises relative to potential and prices rise faster → firms hire, so unemployment falls → the economy moves up and left.
>
> Contract timing matters because costs that are temporarily fixed make extra production profitable. This is why supply slopes upward in the short run, and why the trade-off need not last.

> [!question] 2. Discrimination  
> Classify each as a movement up the curve, a movement down it, or neither.
>
> - (a) Firms across the economy cancel investment projects.
> - (b) A large tax cut arrives when spare workers are already scarce.
> - (c) An earthquake destroys many factories and ports.
> - (d) Inflation drops from 6% to 3%. Did prices fall?

> [!check]- Answer & Why
>
> - (a) **Down and right.** Less investment means less demand, so unemployment rises and inflation falls.
> - (b) **Up and left**, probably with a large rise in inflation because capacity is already tight.
> - (c) **Neither.** Productive capacity is damaged, so this is mainly a supply shock. Inflation and unemployment can both rise.
> - (d) **Prices did not fall.** They are still rising, only more slowly. Inflation is a rate of change, not the price level. You also cannot tell from (d) alone what caused the drop.

> [!question] 3. Novel transfer  
> A central bank's staff report on the imaginary country of Oruna shows an output gap of +3% and unemployment of 3.2%, compared with 5% when output is at potential. The government announces a large new spending programme. A commentator says, "Inflation will hardly move. More spending just means more output."
>
> Assess the claim. Then say what changes if businesses cut investment by enough to offset the new spending exactly.

> [!check]- Answer & Why  
> The claim is **unlikely to hold**. The economy is already well above potential and unemployment is low, so there is little spare capacity. Extra demand should mostly raise inflation, with only a small further fall in unemployment: a move up the steep part of the curve.
>
> If lower investment exactly offsets the new spending, **aggregate demand does not shift** on net, so this pair of changes gives no new movement along the curve. The mix of what is produced changes, and the economy still starts with an overheated position.

> [!question] 4. Spiral link: potential output  
> Officials believe potential output is $1,000 billion. Actual output is also $1,000 billion. Later research suggests potential was really $970 billion. What was the true gap, and how might this mistake have affected their decisions?

> [!check]- Answer & Why  
> They believed the gap was $0\%$. The revised estimate gives
>
> $$
> \frac{1000-970}{970}\times100\%\approx+3.1\%
> $$
>
> The economy was running hot when officials thought it was on target. They might have added demand, or failed to restrain it, and then been surprised by inflation.
>
> This matters for the 1960s. Policymakers early in the decade treated 4% unemployment as an interim target, while later official estimates put the sustainable rate above 5%. Potential output cannot be observed directly, so every gap is an estimate.

### Retention Anchors

**Primitives**

- **Demand-pull inflation:** total spending grows faster than productive capacity.
- **Short-run Phillips curve:** lower unemployment goes with higher inflation, with supply conditions unchanged.

**Causal edges**

- Demand right → gap up → unemployment down and inflation up.
- Demand left → gap down → unemployment up and inflation down.
- Little spare capacity → extra demand shows up more in prices.

**Refuted misconception**

- "A bit more inflation buys lower unemployment forever." The trade-off is temporary and the curve can move.

**Diagnostic habit**

- Check **two** clues. Opposite movements in inflation and unemployment point to demand. Movements in the same direction point to supply.

## Stagflation: The 1973 and 1979 Oil Shocks

## Stagflation: The 1973 and 1979 Oil Shocks

### Advance Organizer

**Where you are:** Chapter 3 is about diagnosing *why* prices are rising. The last unit covered inflation that comes from strong demand. This unit covers inflation that comes from higher production costs.

**Two refreshers:**

- **Drawing the episodes (ch02.it05):** on the aggregate demand (AD) and short-run aggregate supply (SRAS) diagram, the crossing point shows the economy's current price level and real output.
- **The 1960s boom (ch03.it02):** rising demand pushed unemployment down and inflation up, a movement along the short-run Phillips curve.

**The problem this unit solves:** in the 1970s, inflation and unemployment rose *together*. A demand boom alone cannot produce that pattern.

> [!question] Entry Prediction  
> A country imports nearly all its oil. The world oil price suddenly quadruples.
>
> 1. Will the price level rise or fall? Will real output rise or fall?
> 2. The government then raises its spending to protect jobs. What happens to each?
>
> Write down your four directions before opening the answer.

> [!check]- Answer & Why
>
> 1. **Price level up, output down.** Producing and transporting goods now costs more, so firms charge more for any given amount and find less output worth producing.
> 2. **Output up, price level up further.** Extra spending raises demand, but it does nothing to make oil cheaper. It buys back some output at the cost of even higher prices.

### Concrete-to-Abstract Model

#### Concrete: one bakery

A bakery uses fuel to run its ovens and deliver bread. When fuel becomes much more expensive, each loaf costs more to make. The bakery raises its price, sells fewer loaves, and needs fewer worker-hours.

Now picture this happening across transport, farming, factories and power generation at once.

#### Concrete: two historical shocks

- **1973–74:** during an Arab–Israeli war, Arab oil producers cut output and imposed an *embargo* (a ban on sales) on the United States and some other countries. The crude oil price roughly quadrupled, from about $3 to nearly $12 a barrel.
- **1979–80:** the Iranian Revolution disrupted Iran's oil production, and world oil prices more than doubled.

United States, annual figures, rounded:

| Year | CPI inflation | Unemployment rate | Real GDP growth |
| --- | --- | --- | --- |
| 1973 | 6.2% | 4.9% | 5.6% |
| 1974 | 11.0% | 5.6% | −0.5% |
| 1975 | 9.1% | 8.5% | −0.2% |
| 1978 | 7.6% | 6.1% | 5.5% |
| 1979 | 11.3% | 5.8% | 3.2% |
| 1980 | 13.5% | 7.1% | −0.3% |

Oil was not the only force. Food prices also jumped in 1973, government price controls were being removed in 1973–74, and inflation was already high in 1978. From late 1979 the central bank also pushed its policy interest rate very high, which affected output in 1980.

#### Two names for what happened

**Cost-push inflation** is inflation that starts with higher production costs. On the diagram, SRAS shifts left.

**Stagflation** is *stagnation* (weak or falling output, with rising unemployment) occurring together with high inflation.

Cost-push describes a **cause**. Stagflation describes a **set of symptoms**.

#### Representational: the causal chain

```mermaid
flowchart TD
    A["Oil supply disrupted"] --> B["Oil price jumps"]
    B --> C["Production and transport cost more"]
    C --> D["SRAS shifts left"]
    D --> E["Price level rises"]
    D --> F["Real output falls"]
    F --> G["Unemployment rises"]
    E --> H{"Do wages and other prices<br/>rise in response?"}
    H -->|No| I["Prices stay higher,<br/>extra inflation fades"]
    H -->|Yes| J["Costs rise again,<br/>SRAS shifts left again"]
```

#### Abstract: the diagram

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 330" role="img" aria-label="Aggregate demand and supply diagram showing a leftward supply shift and two demand policy responses" width="100%" style="max-width:560px" font-family="sans-serif" font-size="13">  
 <title>Oil shock and two demand responses (svg_diagram)</title>  
 <line x1="80" y1="290" x2="500" y2="290" stroke="currentColor" stroke-width="1.5" />  
 <line x1="80" y1="290" x2="80" y2="30" stroke="currentColor" stroke-width="1.5" />  
 <line x1="280" y1="290" x2="280" y2="40" stroke="currentColor" stroke-width="1" stroke-dasharray="3 5" opacity="0.6" />  
 <line x1="120" y1="265" x2="440" y2="65" stroke="`#3b82f6`" stroke-width="2.5" />  
 <line x1="80" y1="215" x2="340" y2="52.5" stroke="`#ef4444`" stroke-width="2.5" />  
 <line x1="120" y1="65" x2="440" y2="265" stroke="`#10b981`" stroke-width="2.5" />  
 <line x1="220" y1="52.5" x2="480" y2="215" stroke="`#a855f7`" stroke-width="2" stroke-dasharray="7 4" />  
 <line x1="80" y1="115" x2="360" y2="290" stroke="`#f59e0b`" stroke-width="2" stroke-dasharray="7 4" />  
 <circle cx="280" cy="165" r="5" fill="currentColor" />  
 <circle cx="220" cy="127.5" r="5" fill="currentColor" />  
 <circle cx="280" cy="90" r="5" fill="currentColor" />  
 <circle cx="160" cy="165" r="5" fill="currentColor" />  
 <text x="293" y="170" fill="currentColor">E₀</text>  
 <text x="208" y="132" text-anchor="end" fill="currentColor">E₁</text>  
 <text x="293" y="95" fill="currentColor">B</text>  
 <text x="156" y="187" fill="currentColor">C</text>  
 <text x="444" y="62" fill="`#3b82f6`">SRAS₀</text>  
 <text x="338" y="45" fill="`#ef4444`">SRAS₁</text>  
 <text x="444" y="276" fill="`#10b981`">AD₀</text>  
 <text x="482" y="232" text-anchor="end" fill="`#a855f7`">AD up</text>  
 <text x="366" y="283" fill="`#f59e0b`">AD down</text>  
 <text x="160" y="307" text-anchor="middle" fill="currentColor">94</text>  
 <text x="220" y="307" text-anchor="middle" fill="currentColor">97</text>  
 <text x="280" y="307" text-anchor="middle" fill="currentColor">100</text>  
 <text x="72" y="169" text-anchor="end" fill="currentColor">100</text>  
 <text x="72" y="132" text-anchor="end" fill="currentColor">103</text>  
 <text x="72" y="94" text-anchor="end" fill="currentColor">106</text>  
 <text x="80" y="20" text-anchor="middle" fill="currentColor">Price level</text>  
 <text x="500" y="325" text-anchor="end" fill="currentColor">Real output (dotted line = original potential)</text>  
</svg>

**The invariant:** a demand shift moves prices and output in the **same** direction. A supply shift moves them in **opposite** directions.

This is why the 1970s broke the simple 1960s pattern. An adverse supply shock moves the short-run Phillips curve itself, so each unemployment rate now comes with more inflation.

### Worked → Faded Practice + Misconception Repair

#### Worked example: one shock, three choices

Use a simplified economy where $P$ is the price level and $Y$ is real output. Potential output is 100.

- Demand: $P = 200 - Y$
- Supply: $P = Y$

**Step 1: find the starting point.** Set $200 - Y = Y$, so $Y = 100$ and $P = 100$. This is $E_0$.

**Step 2: apply the oil shock.** Costs rise, so supply becomes $P = Y + 6$. Demand is unchanged. Set $200 - Y = Y + 6$, giving $Y = 97$ and $P = 103$. This is $E_1$.

**Step 3: measure the output gap**, using original potential:

$$
\text{Output gap} = \frac{97 - 100}{100} \times 100 = -3\%
$$

**Step 4: protect output.** Demand must rise until $Y = 100$ on the new supply curve: $P = 100 + 6 = 106$. This is point B.

**Step 5: protect the old price level.** Demand must fall until $P = 100$ on the new supply curve: $100 = Y + 6$, so $Y = 94$. This is point C.

| Response | Price level | Output gap | What it gives up |
| --- | --- | --- | --- |
| Leave demand alone ($E_1$) | 103 | −3% | Some of both |
| Raise demand (B) | 106 | 0% | Higher prices |
| Reduce demand (C) | 100 | −6% | Lower output and jobs |

Demand can be raised by stimulus or a lower policy interest rate, and reduced by austerity or a higher rate. Either way, it slides the economy **along SRAS₁**. It cannot move SRAS₁ back.

**Link to potential output:** if expensive oil also lowers what the economy can sustainably produce, say to 98, then output of 97 is only about 1% below potential. A policymaker who still aims for 100 would push demand too far.

#### Faded practice

> [!question] Complete the calculation  
> Demand is still $P = 200 - Y$. A larger shock makes supply $P = Y + 10$. Potential stays at 100.
>
> Step 1 is done for you: $200 - Y = Y + 10$.
>
> Now find (a) $Y$, $P$ and the output gap, (b) the price level if demand restores $Y = 100$, and (c) output if demand restores $P = 100$.

> [!check]- Answer & Why
>
> - **(a)** $Y = 95$, $P = 105$, gap $= -5\%$. The shock raises prices and lowers output.
> - **(b)** $P = 100 + 10 = 110$. Restoring output means accepting the higher cost curve at a larger quantity.
> - **(c)** $100 = Y + 10$, so $Y = 90$. Holding prices down requires demand to fall enough to offset the whole cost increase.
>
> The larger the supply shift, the more costly it is to fully protect either goal.

#### Second-round effects

**Second-round effects** occur when wages and prices are raised *in response to* the first burst of inflation. Workers seek raises to recover lost purchasing power, firms raise prices to cover those wages, and some contracts automatically adjust with the CPI.

This differs from the bakery charging more because its own fuel bill rose, which is still part of the first round.

Suppose there is no other inflation. In year 1, fuel is 8% of the consumer basket and rises 50%. Goods that use fuel heavily are 30% of the basket and rise 4%.

$$
\text{First round} = (0.08 \times 50) + (0.30 \times 4) = 4.0 + 1.2 = 5.2\%
$$

In year 2, oil stays at its new high price:

| Case | Index at start | End of year 1 | End of year 2 | Year-2 inflation |
| --- | --- | --- | --- | --- |
| No second-round effects | 100 | 105.2 | 105.2 | 0% |
| Wage and price responses add 3% | 100 | 105.2 | about 108.4 | 3% |

#### Misconception repair

**"Inflation happens only when the economy is booming."** False. In 1974 and 1975, US inflation was high while real GDP fell. Higher costs can raise prices even while firms cut production.

**"One oil-price jump causes permanently rising inflation."** False. A one-time jump raises the price **level**. Inflation is the **rate of change** of that level. Once the increase has passed through, this source of inflation stops, even though prices remain higher. Continued inflation needs further shocks, second-round responses or other continuing pressure.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the trade-off  
> In three or four sentences, explain why demand policy cannot remove both the higher inflation and the lower output caused by an oil shock.

> [!check]- Answer & Why  
> The shock raises costs and shifts SRAS left, raising prices while reducing output. Demand policy shifts AD, not this cost-driven supply curve. Raising AD supports output but pushes prices higher. Lowering AD restrains prices but pushes output lower.
>
> A complete answer names **which curve caused the problem** and **which curve policy moves**.

> [!question] 2. Apply it to a new case  
> A country relies on hydroelectric dams. A severe drought makes electricity much more expensive. Inflation goes from 3% to 7%, growth slows from 4% to 1%, and unemployment rises.
>
> (a) A minister says, "Inflation is up, so consumers must be spending too much." Evaluate this.
>
> (b) What would a government spending increase probably do?
>
> (c) Next year electricity stays expensive but rises no further. There are no second-round effects or new shocks. What happens to inflation and the price level?

> [!check]- Answer & Why  
> **(a)** The evidence points mainly to an adverse supply shock. A demand boom would normally raise output along with prices and reduce unemployment. Demand could still be contributing, so it is worth checking spending data.
>
> **(b)** It would raise AD, supporting output and employment while adding to price pressure. It would not refill the reservoirs or directly reduce the cost of generating power.
>
> **(c)** Inflation would tend to return toward its earlier 3%, assuming the other forces behind that 3% are unchanged. The price level would remain above the path it would have followed without the drought. Lower inflation means prices are rising more slowly, not that they have fallen.

### Retention Anchors

**Core primitives**

- **Cost-push inflation:** higher production costs push up prices.
- **Stagflation:** high inflation occurs with weak output and rising unemployment.
- **Second-round effects:** wage and price increases respond to the first burst of inflation.

**Causal edges**

- Adverse supply shock → SRAS left → price level up and output down.
- More demand → output up and prices up.
- Less demand → prices down, relative to doing nothing, and output down.
- Second-round cost increases → SRAS shifts left again.

**Boundary conditions**

- This is a short-run model. A real economy can face supply and demand shocks at once.
- An oil importer also sends more income abroad to pay for fuel, which can weaken demand for domestic goods. An oil exporter gains income, so its results can differ.
- Cheaper oil, new supplies or better energy efficiency can improve the supply side, easing prices while supporting output.
- A supply shock may lower potential output, so check this before judging the output gap.

**Carry forward:** first identify the first-round price shock. Then ask whether other wages and prices are keeping it going.

## Expectations and the Wage–Price Loop

## Expectations and the Wage–Price Loop

**Refresher:** In 1973 and 1979, large oil price jumps pushed costs up, giving economies higher inflation and weaker output at the same time (stagflation).

### Advance Organizer

You can already spot a **cost-push** shock (rising costs drive prices up) and **second-round effects** (that first rise feeds into other wages and prices). This unit answers the next diagnostic question:

> **Will this price shock fade, or will it keep going after the original cause has stopped?**

The answer depends heavily on the people who set wages (employers, workers, unions) and the people who set prices (firms, landlords), and on what they believe is coming.

> [!question] Entry Prediction  
> Two countries import oil. The oil price jumps once, then **stays at its new high level**. In Country A, people believe inflation will soon return to its usual 2%. In Country B, people believe this year's high inflation is the new normal. What happens next year?
>
> 1. Both return to 2%, because oil has stopped rising.
> 2. A returns close to 2%, while B stays high.
> 3. Both stay high, because oil is still expensive.

> [!check]- Answer & Why  
> **Option 2** is the best prediction, other things equal. Oil is still expensive (a high *level*) but no longer rising (a zero *rate of change*), so it adds no new inflation by itself. Option 3 confuses level with rate. Option 1 overlooks that B's wage and price setters may keep raising their own wages and prices because they expect everyone else to.

---

### Intuition to Formalism (Concreteness Fading)

#### A contract is a bet about the future

A bakery and its workers agree today on pay for the next 12 months. What matters to the workers is their **real wage**: what their pay can actually buy.

If both sides expect prices to rise 2%, a 2% raise holds the real wage steady. If they expect 8%, workers ask for about 8%. The bakery may agree if it expects to raise its bread prices about 8% too. The expectation is now written into a contract and a price list.

Britain offers a real case. Under rules introduced in late 1973, many pay deals added extra money automatically once consumer prices had risen past a set threshold. Oil and other costs soared, and the clause was triggered again and again in 1974. Higher prices raised pay, which added to firms' costs. British inflation went above 25% in 1975, with several forces at work besides these clauses.

**Inflation expectations** are the rates of inflation that households, firms and lenders think will occur over a future period, and use when making decisions.

#### Worked example: one shock, three reactions

Assumptions for this simplified economy:

- Normal wage growth and inflation are both 2%.
- Firms raise prices in line with wages, plus any new outside cost.
- Output per hour worked and demand conditions do not change.
- In Year 1, costlier oil adds 4 percentage points to inflation. Oil then stays flat.

Each cell shows **wage rise / inflation**.

| Year | A: keep expecting 2% | B: expect last year's rate | C: B plus "catch-up" |
| --- | --- | --- | --- |
| 1 | 2% / 6% | 2% / 6% | 2% / 6% |
| 2 | 2% / 2% | 6% / 6% | 10% / 10% |
| 3 | 2% / 2% | 6% / 6% | 14% / 14% |

**Why each step happens**

1. **Year 1:** Wages were agreed before the shock, so they rise 2% while prices rise 6%. Real wages fall by roughly 4%.
2. **Column A:** Nobody changes their view of normal. Inflation returns to 2%. The price level stays higher, and real wages stay lower. **The shock fades, but the loss does not vanish.**
3. **Column B:** Workers ask for 6% to keep pace with expected prices. Firms' wage costs rise 6%, so prices rise 6%. Oil is no longer pushing, yet inflation continues.
4. **Column C:** Workers also ask for the lost 4% back ($6 + 4 = 10$). Firms pass that on fully, so real wages do not recover. Workers ask again. Inflation climbs.

Column C shows a conflict over who bears the cost. The country now pays more to foreign oil sellers. If workers insist on their old real wage and firms insist on their old profit margin, their claims add up to more than is available.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 300" width="100%" role="img" aria-label="Line chart of inflation after one shock. With full anchoring it returns to 2 percent, with weak anchoring it fades slowly, with no anchoring it stays at 6 percent.">  
<title>Same shock, three inflation paths (svg_diagram)</title>  
<text x="60" y="18" font-size="13" fill="currentColor">Same shock, three inflation paths (svg_diagram)</text>  
<line x1="60" y1="30" x2="60" y2="250" stroke="currentColor" />  
<line x1="60" y1="250" x2="420" y2="250" stroke="currentColor" />  
<g font-size="12" fill="currentColor">  
<text x="32" y="254">0%</text>  
<text x="32" y="199">2%</text>  
<text x="32" y="144">4%</text>  
<text x="32" y="89">6%</text>  
<text x="32" y="34">8%</text>  
<text x="44" y="270">Year 0</text>  
<text x="145" y="270">1</text>  
<text x="236" y="270">2</text>  
<text x="326" y="270">3</text>  
<text x="416" y="270">4</text>  
<text x="430" y="89">a = 0: stays high</text>  
<text x="430" y="152">a = 0.25: slow fade</text>  
<text x="430" y="199">a = 1: quick return</text>  
</g>  
<polyline points="60,195 150,85 240,85 330,85 420,85" fill="none" stroke="`#d9534f`" stroke-width="3" />  
<polyline points="60,195 150,85 240,112.5 330,133 420,148.5" fill="none" stroke="`#d98c00`" stroke-width="3" stroke-dasharray="8 4" />  
<polyline points="60,195 150,85 240,195 330,195 420,195" fill="none" stroke="`#2e8b9e`" stroke-width="3" stroke-dasharray="2 4" />  
</svg>

The letter $a$ in the chart is defined below.

#### Naming the pattern

A **wage–price spiral** is a feedback loop: higher prices lead to bigger wage claims, which raise costs, which raise prices again. It can hold inflation at a high rate (column B) or push it higher (column C). Some economists reserve "spiral" for the accelerating case.

Expectations are **anchored** when people's *long-run* inflation expectations barely move as current inflation moves. They may expect high inflation next year and still expect a return to normal several years out.

```mermaid
flowchart TD
    S["New shock: imported oil costs more"] --> P["Prices rise"]
    P --> Q{"Is higher inflation expected to last?"}
    Q -->|"No: anchored"| N["Wages and prices set on the usual rate"]
    N --> F["Inflation fades, price level stays higher"]
    Q -->|"Yes"| W["Bigger wage claims"]
    Q -->|"Yes"| R["Firms raise prices in advance"]
    W --> C["Firms' costs rise"]
    C --> R
    R --> P
    M["Total spending keeps growing"] -.->|"lets buyers pay"| R
```

#### The abstract rule

Write inflation as $\pi$ and expected inflation as $\pi^e$. A useful simplification is:

$$
\pi \approx \pi^e + \text{demand pressure} + \text{new supply shock}
$$

With no demand pressure and no new shock, inflation tends toward whatever people expect. To describe how they form that expectation:

$$
\pi^e = a \times \pi_{\text{usual}} + (1-a) \times \pi_{\text{last year}}
$$

Here $a$ runs from 0 to 1 and measures **anchoring strength**. It is a teaching device, not an official statistic. After a one-time shock, the gap above the usual rate is multiplied by $(1-a)$ each year.

> [!question] Faded Example  
> The usual rate is 3%. A one-time shock adds 6 points in Year 1, so inflation is 9%. Let $a = 0.5$, with no demand pressure or further shocks.
>
> 1. Year 2: $\pi = 0.5 \times 3 + 0.5 \times 9 =$ ?
> 2. Year 3: set up the calculation yourself.
> 3. What would Year 3 be if $a = 0$?

> [!check]- Answer & Why
>
> 1. **6%.** Half the 6-point gap disappears.
> 2. $0.5 \times 3 + 0.5 \times 6 =$ **4.5%**. The remaining 3-point gap halves again.
> 3. **9%.** With no anchor, last year's rate simply repeats. The shock is over, but its inflation is carried forward by expectations.

---

### First-Principles Mechanism & Misconceptions

#### Why a belief can change a price

Many wages, rents and price lists are set **in advance** and changed only occasionally. Whoever sets them must guess what costs and rival prices will be while the agreement lasts. Nobody wants to be left behind, so the guess goes into the number.

The loop has limits:

- **Power to reset.** If workers cannot win bigger raises, or firms cannot charge more without losing their customers, the loop weakens.
- **Spending must keep up.** Higher prices can persist only if buyers can pay them without sharply cutting purchases. Bank lending can help supply that spending: when firms borrow to cover a larger payroll, the bank creates a new deposit. It is not just handing over an earlier saver's money. Creditworthy demand, bank capital and the policy interest rate limit this lending.
- **Anchors can slip.** If inflation stays high for long enough, people may stop believing it will return.

#### Misconception 1: "Expectations are just opinions"

> [!question] Predict  
> A weather forecast cannot make it rain. Can an inflation forecast make prices rise? Why might it differ?

> [!check]- Answer & Why  
> **Refute:** Clouds do not read forecasts. The people who set prices do. A firm expecting 8% cost increases may raise its price list now.
>
> **Repair:** A belief affects inflation when it **changes decisions**, especially wage and price decisions. It is not all-powerful: demand, competition and bargaining power limit what people can actually charge.

#### Misconception 2: "Persistent inflation has one cause"

> [!question] Predict  
> US inflation was high through much of the 1970s. Was that just oil? Name what else you would check.

> [!check]- Answer & Why  
> **Refute:** Inflation was already rising in the late 1960s, before the 1973 oil shock, as strong demand pushed unemployment below 4%. Later came food and oil shocks, rising expectations and policy choices that did not stop the momentum.
>
> **Repair:** Check each term of the rule: **expectations, demand pressure and new shocks**. Also ask what keeps spending growing. Several can act together, and their importance can change over time.

#### Spiral link: the 1960s Phillips curve

The short-run Phillips curve linked lower unemployment with higher inflation. Compare two US years (annual averages, rounded):

| Year | Unemployment | Consumer price inflation |
| --- | --- | --- |
| 1968 | 3.6% | 4.2% |
| 1970 | 4.9% | 5.7% |

Unemployment **and** inflation were both higher in 1970. One major explanation is that rising expected inflation **shifted the curve upward**: each unemployment rate now came with more inflation than before. This was a shift of the curve, not a movement along it. Two years of data alone cannot prove the cause.

---

### Contrasting Cases

#### Japan: two oil shocks

|  | 1974 | 1980 |
| --- | --- | --- |
| Spring pay settlements | about 33% | about 7% |
| Consumer price inflation | about 23% | about 8% |
| Setting | Inflation already high, after rapid money and credit growth | Unions showed restraint, and the central bank acted sooner |

The second episode had far less wage–price feedback. Other conditions differed too, so wage behaviour is not the whole explanation.

#### United States: two high-inflation episodes

|  | 1979–80 | 2021–23 |
| --- | --- | --- |
| Peak 12-month inflation | nearly 15% | about 9% |
| Long-run expectations | around 8% or higher | stayed around 3% |
| What followed | Lowering inflation was prolonged and painful | Inflation fell to about 3% by mid-2023 |

Anchoring helps explain the difference. Easing supply disruptions, falling energy prices and higher policy interest rates also matter in the recent episode. About 3% was still above the central bank's stated 2% goal.

#### Non-examples: not every price rise is a spiral

- **A one-time tax step.** Japan raised its sales tax on goods and services from 5% to 8% in 2014. Measured inflation jumped. A year later, that jump dropped out of the 12-month comparison, without a lasting wage–price spiral.
- **Repeated outside shocks.** If oil rises sharply again every year, inflation can stay high even with firmly anchored expectations. Persistence alone does not prove a loop.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, trace how an expectation becomes an actual price. Then explain why anchoring lets a one-time shock fade.

> [!check]- Answer & Why  
> People expect higher inflation, so they seek higher wages or plan higher prices. Higher wages raise firms' costs, which can raise prices and confirm the belief. When expectations are anchored, new wage and price decisions stay near the usual rate. Once the outside cost stops rising, little remains to carry the higher inflation forward. The price level need not fall back.

> [!question] 2. Discrimination  
> Current inflation rises from 2% to 8% in two countries.
>
|  | Long-run expected inflation | Wage growth |
| --- | --- | --- |
| X | 2.0% → 2.2% | 3% → 4% |
| Y | 2.0% → 6.0% | 3% → 9% |
>
> Which faces more persistent inflation? Calculate how far long-run expectations moved per point of current inflation.

> [!check]- Answer & Why  
> **Country Y.** X: $0.2 / 6 \approx 0.03$ points per point. Y: $4 / 6 \approx 0.67$. Y's long-run beliefs have moved substantially and its wage growth has jumped, both warning signs of a loop. X looks anchored, though further shocks could still keep its inflation high.

> [!question] 3. Novel transfer  
> A country puts a **tariff** (a tax on imports) on steel, raising prices once. Name the conditions under which this could turn into persistent inflation, and one observation that would reassure you.

> [!check]- Answer & Why  
> It is more likely to persist if higher prices raise long-run expectations, workers win compensating raises, firms pass those costs on and total spending keeps growing. Reassuring signs include stable long-run expectations and wage growth close to its earlier pace. A tariff's first price effect alone is a change in the price level, not proof of ongoing inflation.

> [!question] 4. Spiral link and rearranging  
> The usual rate is 2%. Last year's inflation was 6%. With no demand pressure or new shock, this year's inflation is 5%. Find $a$. Then explain how weak anchoring would affect the Phillips curve.

> [!check]- Answer & Why
>
> $$
> 5 = 2a + 6(1-a) = 6 - 4a \quad\Rightarrow\quad a = 0.25
> $$
>
> Expectations are weakly anchored: most of last year's gap carries over. If recent high inflation raises expected inflation, the short-run Phillips curve shifts upward. Policymakers then face higher inflation at each unemployment rate.

---

### Retention Anchors

**Primitives**

- **Inflation expectations:** forecasts that enter wage and price decisions.
- **Wage–price spiral:** wages and prices repeatedly feeding each other.
- **Anchored expectations:** long-run beliefs that barely move with current inflation.

**Causal edges**

- Shock + anchored expectations → inflation tends to fade, but the price level can stay higher.
- Shock → higher expected inflation → wage claims and price increases → continuing inflation.
- A loop that continues needs spending that keeps growing.

**Refuted**

- "Expectations are just opinions." They matter when people act on them.
- "Persistent inflation has one cause." Check expectations, demand, new shocks and what sustains spending.

## Who Pays for a Surprise Inflation?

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

## Hyperinflation: Zimbabwe 2007–08 and Venezuela

## Hyperinflation: Zimbabwe 2007–08 and Venezuela

### Advance Organizer

**Where you are.** You have studied demand-pull inflation, cost-push inflation and the wage–price loop. This unit looks at the extreme case, where people stop wanting to hold the money itself.

**Three refreshers**

- **What limits bank lending (ch01.it04):** banks are held back by capital, by the supply of creditworthy borrowers and by the policy interest rate, not by a pile of deposits waiting to be handed out.
- **Government budgets (ch02.it06):** a deficit means the government spends more than it collects, which can add to demand.
- **Expectations (ch03.it04):** if people expect higher prices, their wage and price decisions can help produce them.

**Two earlier ideas return.** A bank loan creates a new deposit (ch01.it02), and banks pay one another using **reserves**, which are their balances at the central bank (ch01.it03).

**The puzzle.** Zimbabwe and Venezuela created money and prices exploded. The United States created a huge amount of reserves after 2008 and inflation stayed low. Why?

> [!question] Entry Prediction
>
> - **Country A:** the central bank creates reserves and uses them to buy existing government bonds *from banks*. Reserves triple.
> - **Country B:** harvests fail. The government cannot cover its wage bill, so the central bank creates money to pay it. The money in people's hands rises 40% in a month.
>
> Which country is in danger? Will Country B's prices rise by exactly 40%? Write down your reason before opening the answer.

> [!check]- Answer & Why  
> **Country B is in far more danger.** Its new money arrives as someone's income while there are fewer goods to buy.
>
> Prices need **not** rise by 40%. They can rise by much more if people rush to spend and output falls. Country A's banks hold a different asset, but no household has received new income.

---

### Concrete-to-Abstract Model

#### Episode 1: Zimbabwe

- **Fewer goods:** the IMF estimated that real GDP fell about 14 percent in 2008, after a 40 percent cumulative decline over 2000–07. [imf](https://www.imf.org/external/np/sec/pn/2009/pn0953.htm)
- **Central-bank spending:** the Reserve Bank of Zimbabwe carried out government-like spending of its own (called **quasi-fiscal** activity), estimated at 36 percent of GDP in 2008. [imf](https://www.imf.org/en/News/Articles/2015/09/28/04/53/pn0953)
- **Taxes stopped keeping up:** budget revenue fell from 25 percent of GDP in 2005 to 4 percent in 2008, as economic decline and hyperinflation ate away the value of taxes owed. [imf](https://www.imf.org/external/np/sec/pn/2009/pn0953.htm)
- **The peak:** Hanke and Kwok estimate a monthly inflation rate of 79.6 billion percent in mid-November 2008. [law-journals-books.vlex.com](https://law-journals-books.vlex.com/vid/measurement-zimbabwe-hyperinflation-67231380)
- **The end:** hyperinflation stopped once the Zimbabwe dollar died out and people used foreign currency instead (**dollarization**). [imf](https://www.imf.org/external/np/sec/pn/2009/pn0953.htm)

**Uncertainty label.** These inflation figures are estimates, not precise measurements, because official reporting broke down. The IMF's own estimate was that twelve-month inflation peaked in September 2008 at almost 500 billion percent, which differs greatly from the Hanke–Kwok series. [imf](https://www.imf.org/en/News/Articles/2015/09/28/04/53/pn0953)

#### Episode 2: Venezuela

- **Money paid for the gap:** an IMF paper reports that fiscal deficits averaging 16.8 percent of GDP in 2014–2019 were financed by money creation as oil and tax revenue dropped. [elibrary.imf.org](https://www.elibrary.imf.org/downloadpdf/view/journals/087/2022/019/article-A001-en.pdf)
- **Fewer goods:** the same paper reports that the economy shrank by about 75 percent between 2013 and 2021. [elibrary.imf.org](https://www.elibrary.imf.org/downloadpdf/view/journals/087/2022/019/article-A001-en.pdf)
- **The peak:** monthly inflation topped 200 percent in January 2019 and had fallen below 50 percent by February 2021. [elibrary.imf.org](https://www.elibrary.imf.org/downloadpdf/view/journals/087/2022/019/article-A001-en.pdf)

**Uncertainty label.** For 2018, the central bank's figure was 130,060%, while the IMF's estimate at the time was 929,797%. Sources also disagree on the start date, and researchers still examine how much came from money growth and how much from the exchange rate (the price of foreign money in local money). [CNN](https://www.cnn.com/2019/05/29/economy/venezuela-inflation-intl)[onlinelibrary.wiley.com](https://onlinelibrary.wiley.com/doi/full/10.1111/kykl.70073)

---

#### Concept 1: Monetary financing of deficits

**Monetary financing** means the government's gap is covered by money newly created by the central bank, not by taxes or by borrowing existing money from savers.

Follow 100 units paid to a teacher:

| Step | Central bank | Teacher's bank | Government | Teacher |
| --- | --- | --- | --- | --- |
| 1. Government gives the central bank an IOU | IOU +100 (asset); government deposit +100 (liability) | no change | deposit +100 (asset); IOU +100 (liability) | no change |
| 2. Government pays the salary | government deposit −100; bank's reserves +100 (both liabilities) | reserves +100 (asset); teacher's deposit +100 (liability) | deposit −100 | deposit +100 (income) |

Reserves **and** the teacher's deposit both rise. No saver gave up a deposit to make this happen.

Compare three routes:

| Route | Total reserves | Broad money | Who gets new income? |
| --- | --- | --- | --- |
| A. Government borrows from savers, then spends | unchanged after spending | unchanged | teacher is paid, but savers gave up deposits |
| B. Central bank creates money for government spending | up | up | teacher, with no one giving up a deposit |
| C. Central bank buys existing bonds from banks | up | unchanged at that step | nobody |

If the central bank buys bonds from a non-bank, such as a pension fund, broad money does rise. The seller has only swapped a bond for a deposit, though, and is no richer at the moment of the trade.

#### Concept 2: The quantity equation

**Concrete.** A tiny economy has 100 units of money. In one month it produces 500 loaves priced at 1 each. Spending is 500, so each unit of money must have been spent 5 times on average.

**Representational.**

| Symbol | Meaning | Loaf economy |
| --- | --- | --- |
| $M$ | stock of money | 100 |
| $V$ | **velocity**: times an average unit is spent on new output per period | 5 |
| $P$ | price level | 1 |
| $Y$ | real output | 500 |

**Abstract.** Velocity is *defined* as total spending divided by the money stock:

$$
V \equiv \frac{PY}{M}
$$

Multiply both sides by $M$:

$$
MV = PY
$$

This is the **quantity equation**. It is true by definition, so by itself it does not say what causes what. It becomes an explanation only when you have evidence about how $M$, $V$ and $Y$ move.

To compare two periods, solve for $P$ and divide the new value by the old:

$$
\frac{P_1}{P_0}=\frac{(M_1/M_0)\times(V_1/V_0)}{Y_1/Y_0}
$$

**Invariant:** price factor = money factor × velocity factor ÷ output factor.

A "factor" is the new value divided by the old one, so a 40% rise is 1.4 and a 20% fall is 0.8.

#### Concept 3: Hyperinflation

The usual marker for **hyperinflation** is price increases above 50 percent per month. Compounded for a year, 50% a month gives $1.5^{12} \approx 129.7$. Something costing 100 would cost about 12,970. [lsa.umich.edu](https://sites.lsa.umich.edu/mje/2026/03/13/opinion-a-warning-for-modern-economies-hyperinflation-and-monetary-breakdown-in-zimbabwe/)

The number is only the marker. The deeper change is that rising prices start feeding their own causes.

```mermaid
flowchart TD
    Y["Output collapses"] -->|fewer goods| P["Prices surge"]
    Y -->|smaller tax base| D["Deficit widens"]
    D --> M["Central bank creates money"]
    M -->|more money M| P
    P -->|people dump money| V["Velocity V rises"]
    V -->|faster spending| P
    P -->|taxes lose value before collection| D
```

There are two loops:

1. **The flight loop.** Money loses value by the day, so you spend it at once. Higher $V$ raises $P$, which makes you hurry even more.
2. **The budget loop.** A tax bill set last month buys much less when paid. The deficit widens, more money is created, and each new batch buys less than the one before.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: A money-financed collapse

The numbers are invented to make the arithmetic visible. They are not Zimbabwean or Venezuelan data.

**Start:** $M=100$, $V=5$, $Y=500$, $P=1$.  
**One month later:** $M$ rises 40%, $V$ rises from 5 to 7.5, and $Y$ falls 20%.

| Step | Calculation | Why |
| --- | --- | --- |
| New money | $100 \times 1.4 = 140$ | the deficit is financed with new money |
| New velocity | $7.5$ | people hurry to get rid of it |
| New output | $500 \times 0.8 = 400$ | production has collapsed |
| New price level | $P = \dfrac{140 \times 7.5}{400} = 2.625$ | solve $MV=PY$ for $P$ |

Prices rose **162.5% in one month**, although money rose only 40%.

Do not add the percentages. $40 + 50 + 20 = 110$ is wrong because the changes multiply and divide: $1.4 \times 1.5 \div 0.8 = 2.625$.

#### Worked Example 2: Money grows, prices barely move

Again invented: broad money rises 6%, velocity falls 4% and output rises 1%.

$$
\frac{P_1}{P_0}=\frac{1.06 \times 0.96}{1.01}\approx 1.0075
$$

Prices rise about **0.75%**. Slower spending and extra output absorb most of the new money. Reserves could have doubled during this time, because reserves held by banks are not themselves spending by households.

The real US case shows the same logic. Measured as cash plus reserves (the **monetary base**), money grew about 33 percent a year from 2008 to 2013, with output growth just under 2 percent. Inflation stayed below 2 percent, and the velocity of that base fell sharply. [stlouisfed](https://www.stlouisfed.org/On-The-Economy/2014/September/What-Does-Money-Velocity-Tell-Us-about-Low-Inflation-in-the-US)[stlouisfed](https://www.stlouisfed.org/on-the-economy/2014/september/what-does-money-velocity-tell-us-about-low-inflation-in-the-us)

> [!question] Faded Step: Your turn  
> Start with $M=200$, $V=4$, $Y=800$, $P=1$. Next month money rises 50%, velocity becomes 6 and output falls 25%.
>
> 1. New $M$ = ?
> 2. New $Y$ = ?
> 3. New $P$ = ?
> 4. Does the monthly change pass the hyperinflation marker?

> [!check]- Answer & Why
>
> 1. $M = 200 \times 1.5 = 300$
> 2. $Y = 800 \times 0.75 = 600$
> 3. $P = \dfrac{300 \times 6}{600} = 3$
> 4. **Yes.** Prices tripled, a 200% monthly rise, well above 50%.
>
> **Why:** more money (×1.5) and faster spending (×1.5) chase fewer goods (÷0.75). Together that gives ×3.

---

#### Misconception Repair

**"Any rise in money raises prices immediately and proportionally."**  
This holds only if $V$ and $Y$ stay fixed. The US case above is one counterexample. Even Zimbabwe had a period, in 2004, when velocity fell substantially and inflation stopped tracking money growth as it had before. A temporary gap between money and prices does not mean the danger has gone. [imf](https://www.imf.org/en/publications/wp/issues/2016/12/31/suppressed-inflation-and-money-demand-in-zimbabwe-18743/index.json)

**"Hyperinflation is ordinary inflation, only faster."**

|  | Moderate or high inflation | Hyperinflation |
| --- | --- | --- |
| Holding money | costly but still normal | avoided wherever possible |
| Pricing and saving | mostly still in local money | often shifts to foreign money or goods |
| Feedback | may include a wage–price loop | flight from money plus a collapsing budget |
| What ending it takes | cooling demand, easing supply or steadying expectations | usually a break in how the government is financed, often with a new or foreign currency |

The last row is a general tendency, not a law.

**"Banks sitting on reserves will eventually lend them all to the public."**  
Households do not borrow reserves. A bank lends by creating a deposit, then uses reserves to settle payments with other banks. More reserves therefore do not automatically create creditworthy borrowers or new loans.

**"A government's debt works just like a household's."**  
A household cannot create the money it owes. A government with its own central bank may be able to create its own currency, but it cannot create goods, or another country's currency. Avoiding default this way can still destroy the currency's buying power.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> Without looking back, derive $MV=PY$ from the definition of velocity. Then explain why money-financed deficits during an output collapse can explode prices, while idle reserves may not.

> [!check]- Answer & Why  
> **Derivation:** $V \equiv PY/M$. Multiply by $M$ to get $MV = PY$.
>
> **Explosion:** monetary financing raises $M$ by putting new deposits into people's hands. Collapsing output lowers $Y$. Flight from money raises $V$. Since $P = MV/Y$, all three push prices up.
>
> **Idle reserves:** swapping bonds for reserves with banks does not by itself add household deposits or income. If you instead measure $M$ as the monetary base, the extra idle reserves show up as a lower $V$.
>
> **Limit:** say "may not", not "cannot". If lending, spending or output conditions change, the result can change too.

> [!question] 2. Transfer: an unseen shock  
> A copper-exporting country sees the copper price halve. The government keeps spending, and the central bank creates money to cover the gap. In one month $M$ rises 80%, $V$ goes from 5 to 9 and $Y$ falls 10%. The government then announces it will remove three zeros from every banknote, price and account.
>
> (a) By what percentage did prices change?  
> (b) Will removing the zeros stop the inflation?  
> (c) What would you want to see changed?

> [!check]- Answer & Why  
> **(a)** $\dfrac{1.8 \times (9/5)}{0.9} = \dfrac{1.8 \times 1.8}{0.9} = 3.6$. Prices rose **260%** in the month, which is hyperinflation.
>
> **(b)** **No.** Removing zeros changes the unit used to count money and prices. It does not close the deficit, restore output or make people want to hold the currency.
>
> **(c)** Look for a credible end to money-financed deficits (less spending, more revenue or genuine outside funding), plus recovery in output. Each has trade-offs: spending cuts and higher taxes can deepen hardship. Adopting a foreign currency can stop the local money creation, but the government gives up the ability to create the money its economy uses.

---

### Retention Anchors

**Core primitives**

- **Monetary financing:** new central-bank money covers a government's gap.
- **Quantity equation:** $MV=PY$, true because of how $V$ is defined.
- **Hyperinflation:** the usual marker is above 50% a month, typically with a flight from money.

**Causal edges**

- Deficit → money creation → more income chasing goods → higher prices
- Output collapse → fewer goods and less tax revenue
- Fast-rising prices → faster spending → even faster-rising prices
- Fast-rising prices → weaker real tax revenue → wider deficit → more money creation

**Boundary conditions**

- $MV=PY$ alone does not prove that $M$ caused $P$.
- For large changes, multiply and divide factors instead of adding percentages.
- New reserves are not the same as new household income.
- Low inflation after one episode of money creation does not show that money creation is always safe.

**Carry forward:** ask three questions of any price shock. Where did the new money go? How fast is it being spent? What is happening to output?

## Chapter 3 Synthesis: Inflation: Diagnosing a Price Shock

This chapter gives you one routine for any price shock: **measure** it, find its **source**, check whether it is **spreading**, and ask **who pays**.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    DEM["Spending grows faster than capacity"] --> PR["Prices rise"]
    SUP["Adverse supply shock raises costs"] --> PR
    DEM --> HOT["Output up, unemployment down"]
    SUP --> WEAK["Output down, unemployment up"]

    PR -.->|"measured by"| IDX["Price index: headline and core"]

    PR --> EXP{"Do expectations and pay demands rise?"}
    EXP -->|"No"| FADE["Inflation tends to fade, price level can stay higher"]
    EXP -->|"Yes"| LOOP["Wage and price increases feed each other"]
    LOOP --> PR
    KEEP["Continued spending growth"] -->|"sustains"| LOOP

    PR --> SUR{"Different from what was expected?"}
    SUR -->|"Higher"| PAY["Payers of locked sums gain, receivers lose"]
    SUR -->|"Lower"| REC["Receivers of locked sums gain, payers lose"]

    DEF["Government deficit"] --> MON["Financed with new money"]
    MON --> DEM
    PR -->|"if very fast"| TAX["Real tax revenue falls"]
    TAX --> DEF
    PR -->|"if very fast"| VEL["People spend money faster"]
    VEL --> DEM
    COL["Output collapse"] --> SUP
    COL -->|"less tax revenue"| DEF
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Headline** vs **B: Core** | You want the change in the whole basket | You want the change without food and energy | Treating core as "the true cost of living," or assuming it is always lower |
| **A: Price level** vs **B: Inflation rate** | You ask how expensive things are | You ask how fast they are getting more expensive | Reading falling inflation as falling prices |
| **A: Demand-pull** vs **B: Cost-push** | Inflation rises while unemployment falls | Inflation and unemployment rise together | Diagnosing from the price data alone |
| **A: First-round shock** vs **B: Second-round effects** | The rise comes directly from the original shock | Other wages and prices respond and keep it going | Calling every price increase a spiral |
| **A: Anchored** vs **B: Unanchored expectations** | Long-run forecasts barely move | Long-run forecasts follow current inflation upward | Judging from short-term forecasts only |
| **A: Expected** vs **B: Surprise inflation** | Contracts could price it in beforehand | Actual inflation differs from what was built in | Saying all inflation shifts wealth from lenders to borrowers |
| **A: High inflation** vs **B: Hyperinflation** | Prices rise quickly but below the usual marker | Monthly inflation is above 50%, typically with a flight from money | Comparing an annual rate with a monthly marker |
| **A: New reserves** vs **B: New spendable income** | The central bank adds to banks' balances | Households or firms receive money they can spend | Assuming both raise prices in the same way |

### Interleaved Practice Set

> [!question] Problem 1: Two years in Marisol  
> Marisol's basket is 30% food, 10% energy and 60% everything else. Use these weights in both years.
>
|  | Food | Energy | Everything else |
| --- | --- | --- | --- |
| Year 1 price change | +8% | +30% | +3% |
| Year 2 price change | 0% | 0% | +6% |
>
> In Year 1, unemployment rose from 5% to 6.5%. In Year 2, wage deals averaged 7% and long-run inflation expectations rose from 2% to 5%.
>
> (a) Find headline and core inflation for each year. (b) Diagnose each year. (c) A minister says, "Inflation halved, so our cost problem is reversing." Is that right?

> [!check]- Answer & Why  
> **(a)**
>
> - Year 1 headline: (0.30 × 8) + (0.10 × 30) + (0.60 × 3) = 2.4 + 3.0 + 1.8 = **7.2%**
> - Year 1 core: 1.8 ÷ 0.60 = **3%**
> - Year 2 headline: 0.60 × 6 = **3.6%**
> - Year 2 core: 3.6 ÷ 0.60 = **6%**
>
> **(b)** Year 1 looks like **cost-push**: food and energy drive most of the rise, and unemployment goes up. Year 2 looks like **second-round effects**: food and energy are flat, but other prices have sped up alongside higher wage deals and expectations. For this to continue, spending has to keep growing, so check that too.
>
> **(c)** No. Headline inflation halved, but prices still rose. Over two years the price level rose by 1.072 × 1.036 = 1.111, or about **11.1%**. Core inflation also doubled, so the problem has spread. Note that core is now *above* headline.

> [!question] Problem 2: A boom and three contracts  
> A country with little spare capacity increases spending. Unemployment falls from 6% to 4%. People expected 2% inflation, but it turns out to be 6%.
>
> - Ana's pay rose 2%.
> - Ben's savings earned a fixed 3%.
> - Lena must repay a fixed $106,000 at the end of the year, and her pay rose 6%.
>
> (a) What type of inflation is this? (b) What happened to each person's position? (c) Can the government keep unemployment at 4% by holding inflation at 6%?

> [!check]- Answer & Why  
> **(a)** **Demand-pull.** Inflation rose while unemployment fell, and there was little spare capacity to absorb the extra spending.
>
> **(b)**
>
> - Ana: 1.02 ÷ 1.06 = 0.962, so her real pay **fell about 3.8%**.
> - Ben: 1.03 ÷ 1.06 = 0.972, so his savings **lost about 2.8%** of buying power despite earning interest.
> - Lena: her repayment is worth $106,000 ÷ 1.06 = **$100,000** in start-of-year dollars. At the expected 2%, it would have been about $103,922. She **gains**, and her lender loses.
>
> **(c)** Not reliably. Once people expect 6%, they build it into wages and contracts, and the short-run Phillips curve shifts up. Holding unemployment below its sustainable rate would then tend to need inflation above 6%, and rising further.

> [!question] Problem 3: Same headline, different economies  
> Both countries have 7% headline inflation.
>
|  | Northland | Southland |
| --- | --- | --- |
| Core inflation | 6.5% | 2.5% |
| Unemployment | Falling, unusually low | Rising |
| Main price movement | Broad-based | Imported energy |
| Long-run expectations | Edging up | Steady at 2% |
>
> Where is the case for reducing demand stronger? What would change your view of the other country?

> [!check]- Answer & Why  
> The case is stronger in **Northland**. Broad price rises and low unemployment point to excess demand. Reducing demand can lower inflation while bringing an overheated economy back toward capacity.
>
> **Southland** looks like a supply shock with anchored expectations. Reducing demand would hold prices lower than they would otherwise be, but it would also deepen the fall in output and jobs. Waiting can be reasonable.
>
> Your view should change if Southland's long-run expectations rise, core inflation climbs, or wage and price increases start feeding each other. Then the risk of persistent inflation makes a stronger case for acting, even though it is costly.

> [!question] Problem 4: The printing press  
> A government pays its workers with newly created money. Over one year, the money supply rises 200%, velocity rises 50% and real output falls 10%.
>
> (a) How much does the price level rise? (b) Is this hyperinflation by the usual marker? (c) Does the equation $MV=PY$ by itself prove that money caused the rise?

> [!check]- Answer & Why  
> **(a)** Use factors: $P$ factor = (3.0 × 1.5) ÷ 0.9 = **5**. Prices are five times as high, a rise of **400%**. Adding 200 + 50 + 10 gives the wrong answer.
>
> **(b)** Not on these figures, if the rise was spread evenly. A fivefold rise over 12 months is about **14% a month**, below the 50% marker. A steady 50% a month would multiply prices about 130 times in a year. An annual figure can also hide individual months above the marker.
>
> **(c)** No. The equation is an identity. The causal case comes from the evidence: the new money reached people as spendable pay, it was spent faster, and fewer goods were available.

### Novel Transfer Challenge

> [!question] The dragon-gold crisis  
> An online game has its own currency, gold. In one month:
>
> - An update cuts the amount of ore that players can mine.
> - A bug pays huge gold rewards for an easy quest, and it keeps running.
> - Players start swapping gold for items as soon as they receive it.
> - Before all this, players expected stable prices.
>
> The players' basket is 50% potions, 20% ore and 30% cosmetic items. Prices rose 40%, 100% and 10% respectively.
>
> Last month, Kai borrowed 1,000 gold, to be repaid as exactly 1,000 gold now.
>
> (a) Measure the month's inflation. Is it hyperinflation by the usual marker? (b) Separate the causes. (c) Who gained from the loan? (d) The developer proposes only restoring the ore supply. Will that end the inflation?

> [!check]- Answer & Why  
> **(a)** (0.50 × 40) + (0.20 × 100) + (0.30 × 10) = 20 + 20 + 3 = **43% in one month**. It is below the 50% marker, so it is not hyperinflation by that test. It is still extreme, and the rush to get rid of gold is a warning sign.
>
> **(b)**
>
> - **Supply:** less ore raises its price and may raise the cost of anything made from it.
> - **Money and demand:** the bug puts spendable gold directly into players' hands.
> - **Velocity:** players spend it faster because they no longer want to hold it.
>
> These can operate together, so one cause does not rule out the others. The basket figures alone cannot tell you how much each contributed.
>
> **(c)** **Kai gained.** The 1,000 gold now buys what about 699 gold bought last month (1,000 ÷ 1.43). The lender lost about 30% of the buying power lent. If Kai's own gold income did not rise, repayment can still feel hard.
>
> **(d)** Probably not. More ore would ease one cost and could push ore prices down, but the bug would keep adding gold, and players might keep spending it quickly. The developer should **fix the bug and restore supply**. It may also need to remove excess gold, for example through optional purchases that take gold out of the game, and give players a believable reason to expect stable prices again.

**Your four-question routine for any price shock**

1. **What moved?** Check the period, the weights, and headline against core.
2. **Why?** Look at output and unemployment for demand or supply clues.
3. **Will it persist?** Check expectations, wages, spending and money.
4. **Who pays?** Find the payments that are locked and those that adjust.


# Central-Bank Decisions and Transmission

## Volcker 1979–82: Breaking Inflation at a Price

## Volcker 1979–82: Breaking Inflation at a Price

> **[Inference] [Unverified] This label covers the whole unit.** It mixes sourced history with textbook-model reasoning and made-up teaching numbers. Tags mark the reasoning and the invented examples.

### Advance Organizer

**Where you are:** Chapter 4, Central-Bank Decisions and Transmission. A **central bank** is the public institution that supplies reserves to banks and steers interest rates. In the United States it is the Federal Reserve, or **the Fed**.

**What you need first**, because this episode joins two earlier chains:

| Secured idea | One-sentence refresher | Why we need it |
| --- | --- | --- |
| What stops banks lending without limit (ch01.it04) | Lending, which creates deposits, is limited by creditworthy loan demand, bank capital and the cost set by the policy interest rate. | It shows how a rate rise reaches spending. |
| The wage–price loop (ch03.it04) | Expected inflation gets built into wage and price decisions, which helps produce that inflation. | It shows why inflation can keep itself going. |

**The problem:** how can a central bank stop high inflation that people have come to expect, and who pays while it does?

> [!question] Entry Prediction  
> It is October 1979. Inflation is above 10% and the Fed announces a serious fight. Which do you predict for the next three years, and why?
>
> - **A.** People believe the announcement, so inflation drops with little harm to jobs.
> - **B.** Very high interest rates lower firms' costs, so prices slow and jobs grow.
> - **C.** Very high interest rates cut spending, so unemployment rises while inflation gradually falls.

> [!check]- Answer & Why  
> **C.** High rates make borrowing expensive, so households and firms spend less. Firms then sell less, hire less and find price rises harder to push through.
>
> A misses that wage deals and habits do not change just because someone makes a speech. B has the cost effect backwards, since interest is a cost to a borrowing firm.

---

### Concrete-to-Abstract Model

#### 1. Start with two people

[Unverified] These two characters are invented.

- **A home builder** borrows to build. When the loan rate jumps, buyers cannot afford mortgages, so she stops building and lays off carpenters.
- **A union negotiator** expected 10% inflation and wanted at least a 10% raise. With factories cutting shifts, he settles for less to protect jobs.

The builder shows **spending falling**. The negotiator shows **wage and price growth slowing**.

#### 2. What happened

On 6 October 1979, the Fed changed its method. It began aiming at a quantity of bank reserves instead of a particular policy interest rate. That let interest rates swing much higher. [stlouisfed](https://www.stlouisfed.org/news-releases/2005/04/18/st-louis-feds-review-reflections-on-monetary-policy-25-years-after-october-1979)

| Year | Inflation (all items) | Core inflation | Unemployment |
| --- | --- | --- | --- |
| 1979 | 11.3% | 9.8% | 5.8% |
| 1980 | 13.5% | 12.4% | 7.1% |
| 1981 | 10.3% | 10.4% | 7.6% |
| 1982 | 6.2% | 7.4% | 9.7% |
| 1983 | 3.2% | 4.0% | 9.6% [library.unt.edu](https://webarchive.library.unt.edu/eot2008/20090509014206/http://www.bls.gov/opub/rtaw/pdf/table35.pdf)[library.unt.edu](https://webarchive.library.unt.edu/web/20121007001655/http://www.bls.gov/cps/prev_yrs.htm) |

*Figures are annual averages.*

The policy interest rate came close to 20%. There was a recession in 1980, then a deeper one from July 1981 to November 1982. Monthly unemployment reached 10.8% in late 1982. [federalreservehistory](https://www.federalreservehistory.org/essays/recession_of_1981_82)[bls](https://www.bls.gov/opub/ted/2019/unemployment-rate-3-point-6-percent-in-april-2019-lowest-since-december-1969.htm)

> [!question] Checkpoint 1  
> Inflation fell from 13.5% in 1980 to 6.2% in 1982. Did prices fall?

> [!check]- Answer & Why  
> No. Prices were still rising, only more slowly. This is **disinflation**: a fall in the inflation *rate*. It is a change in the rate, not a drop in the price level.

#### 3. New idea: the central-bank mandate

A **central-bank mandate** is the set of goals the law gives a central bank. A 1977 law told the Fed to promote maximum employment, stable prices, and moderate long-term interest rates. [federalreservehistory](https://www.federalreservehistory.org/essays/fed-reform-act-of-1977)

The 1979 oil shock you studied in ch03.it03 pushed costs up, on top of inflation that was already high. [Inference] In the short run, the employment and price goals then pulled in opposite directions:

| [Inference] Choice | Jobs, short run | Inflation |
| --- | --- | --- |
| Support spending | Better | Stays high or rises |
| Restrain spending | Worse | Falls over time |

A mandate names the goals. It does not remove the trade-off between them.

#### 4. New idea: monetary tightening

**Monetary tightening** is a central-bank action that makes money and credit dearer or harder to get, in order to slow total spending.

[Inference] Here is the standard model of how it worked in this episode:

```mermaid
flowchart TD
    A["Fed restrains bank reserves"] --> B["Short-term interest rates jump"]
    B --> C["Borrowing gets more expensive"]
    C --> D["Fewer creditworthy borrowers want loans"]
    D --> E["Fewer new loans, slower deposit growth"]
    C --> F["Less spending on homes, cars, equipment"]
    E --> F
    F --> G["Total demand weakens"]
    G --> H["Output falls, unemployment rises"]
    H --> I["Smaller wage and price increases"]
    I --> J["Inflation slows"]
    J --> K["Expected inflation falls"]
    K --> I
```

Notice the loop at the bottom. It is the wage–price loop from ch03.it04, now running **downward**.

> [!question] Checkpoint 2  
> Repair this sentence: "Tightening works because banks run short of savers' deposits to hand on to borrowers."

> [!check]- Answer & Why  
> A better version: "Tightening raises the cost of reserves and loans, so less new lending takes place, and therefore **less new deposit money is created**."
>
> Banks do not simply pass on a fixed pile of deposits. A loan creates a deposit. The chain runs from the lending decision to deposit money.

#### 5. Draw it: two shifts

This reuses the aggregate demand and supply diagram from ch02.it05. **AD** is total demand. **SRAS** is short-run aggregate supply.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 390" width="100%" style="max-width:600px" role="img" font-family="sans-serif" font-size="13">  
<title>(svg_diagram) Disinflation: demand shifts left, then short-run supply shifts down</title>  
<text x="70" y="18" fill="currentColor" font-weight="bold">Two shifts of a disinflation (svg_diagram)</text>  
<line x1="70" y1="340" x2="560" y2="340" stroke="currentColor" stroke-width="1.5" />  
<line x1="70" y1="340" x2="70" y2="35" stroke="currentColor" stroke-width="1.5" />  
<text x="480" y="372" fill="currentColor">Real output</text>  
<text transform="translate(30 290) rotate(-90)" fill="currentColor">Price level (vs. expected path)</text>  
<line x1="380" y1="45" x2="380" y2="340" stroke="currentColor" stroke-dasharray="2 4" />  
<text x="386" y="48" fill="currentColor">Potential output</text>  
<line x1="230" y1="60" x2="500" y2="222" stroke="`#2b7bba`" stroke-width="2.5" />  
<text x="505" y="232" fill="currentColor">AD1</text>  
<line x1="140" y1="84" x2="430" y2="258" stroke="`#2b7bba`" stroke-width="2.5" stroke-dasharray="8 5" />  
<text x="434" y="272" fill="currentColor">AD2</text>  
<line x1="230" y1="240" x2="500" y2="78" stroke="`#d9822b`" stroke-width="2.5" />  
<text x="505" y="78" fill="currentColor">SRAS1</text>  
<line x1="230" y1="318" x2="500" y2="156" stroke="`#d9822b`" stroke-width="2.5" stroke-dasharray="8 5" />  
<text x="505" y="156" fill="currentColor">SRAS2</text>  
<circle cx="380" cy="150" r="5" fill="currentColor" />  
<text x="389" y="154" fill="currentColor">A</text>  
<circle cx="315" cy="189" r="5" fill="currentColor" />  
<text x="296" y="193" fill="currentColor">B</text>  
<circle cx="380" cy="228" r="5" fill="currentColor" />  
<text x="389" y="236" fill="currentColor">C</text>  
<line x1="285" y1="100" x2="182" y2="100" stroke="currentColor" stroke-width="1.5" />  
<path d="M182 100 l10 -5 v10 z" fill="currentColor" />  
<text x="180" y="62" fill="currentColor">1. Tightening</text>  
<line x1="475" y1="106" x2="475" y2="160" stroke="currentColor" stroke-width="1.5" />  
<path d="M475 162 l-5 -10 h10 z" fill="currentColor" />  
<text x="482" y="120" fill="currentColor">2. Lower</text>  
<text x="482" y="136" fill="currentColor">expectations</text>  
<line x1="315" y1="189" x2="315" y2="340" stroke="currentColor" stroke-dasharray="4 4" />  
<line x1="315" y1="350" x2="380" y2="350" stroke="currentColor" stroke-width="3" />  
<text x="312" y="368" fill="currentColor">Output gap</text>  
</svg>

[Inference] Read the diagram as three moments:

- **A → B:** tightening shifts demand left. Output drops below potential, and prices rise more slowly than expected.
- **B → C:** as expected inflation falls, SRAS settles lower than it otherwise would, and output can return to potential.
- **What the picture hides:** a lower point means lower *than the expected path*. It does not mean shop prices actually fell.

#### 6. New idea: the output cost of disinflation

The **output cost of disinflation** is the production an economy gives up, compared with potential, while inflation is being brought down. The jobs lost along the way are its human side.

[Inference] **The invariant:** when expectations adjust slowly, tightening lowers inflation partly by holding output below potential. The faster expectations fall, the smaller that loss tends to be.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: adding up the cost

[Unverified] This economy and its numbers are invented. Normal unemployment is 6%. Assume each 2% of output gap adds 1 point of unemployment.

| Year | Output gap | Unemployment | Inflation at year end |
| --- | --- | --- | --- |
| Start | 0% | 6% | 10% |
| 1 | −3% | 7.5% | 9% |
| 2 | −5% | 8.5% | 6% |
| 3 | −2% | 7% | 4% |
| 4 | 0% | 6% | 4% |

**Step 1: find the gain.** Inflation fell by $10-4=6$ percentage points. We start here to know what was bought.

**Step 2: add the lost output.** $3+5+2=10$. We add across years because each year's lost production is gone. The total is 10% of *one year's* potential output.

**Step 3: find the cost per point.** $10\div6\approx1.7$. Each point of lower inflation cost about 1.7% of a year's output.

**Step 4: connect to people.** In year 2, unemployment is $6+5\div2=8.5\%$. Less output needs fewer workers.

**Step 5: check the timing.** Inflation falls only a little in year 1 and more in year 2. In this story, expectations take time to change.

#### Faded practice: your turn

[Unverified] A second invented economy has potential output of $500 billion per year. Inflation falls from 12% to 4%.

| Year | Actual output ($ billion) |
| --- | --- |
| 1 | 485 |
| 2 | 470 |
| 3 | 490 |
| 4 | 500 |

> [!question] Complete the steps  
> The first step is done: inflation fell by $12-4=8$ points.
>
> 1. Find each year's output gap in percent.
> 2. Find the total output cost in dollars and as a percent of one year's potential.
> 3. Find the cost per point of inflation.

> [!check]- Answer & Why
>
> 1. **Gaps:** $-15/500=-3\%$, then $-6\%$, $-2\%$ and $0\%$. Each gap is measured against potential, not against the year before.
> 2. **Total:** $15+30+10=55$ billion dollars, and $55/500=11\%$. Year 3 still counts: output is recovering but remains below potential.
> 3. **Per point:** $11/8\approx1.4\%$ of a year's potential output.

#### Misconception 1: "The central bank can just announce low inflation, at no cost"

**The evidence against it here:** the Fed announced its change in 1979, yet inflation was higher in 1980. The interest rate on 10-year government borrowing also rose from about 11% in October 1980 to above 15% a year later. [Inference] One explanation, which the Federal Reserve History essay offers only as a possibility, is that lenders expected the Fed to back down once unemployment rose. [federalreservehistory](https://www.federalreservehistory.org/essays/recession_of_1981_82)

[Inference] An announcement matters if people believe it. Belief is easier to earn when the central bank keeps going despite the pain, and signed contracts still take time to run out.

#### Misconception 2: "Higher rates fight inflation by lowering firms' costs"

Interest is a **cost** to a borrowing firm, so a higher rate *raises* it. [Inference] Some firms may even try to pass that cost into prices. Tightening lowers inflation because the fall in demand is expected to outweigh this.

#### A caution about credit

Do not give the Fed all the credit for the numbers. Energy price inflation also slowed sharply, from 30.9% in 1980 to 1.5% in 1982. [library.unt.edu](https://webarchive.library.unt.edu/eot2008/20090509014206/http://www.bls.gov/opub/rtaw/pdf/table35.pdf)

[Inference] Core inflation, which leaves out food and energy, also fell a lot. This suggests the slowdown was broader than cheaper energy alone, though the table cannot separate the causes. Other things were not equal.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain it  
> In five or six sentences, explain why very high interest rates reduced inflation *and* raised unemployment. Use **total demand** and **expectations**.

> [!check]- Answer & Why  
> A strong answer links these steps:
>
> 1. High rates made borrowing expensive, so households and firms spent and borrowed less.
> 2. Total demand fell, and firms sold less than they could produce.
> 3. Firms cut output and jobs, so unemployment rose.
> 4. Weak sales and job fears slowed price and wage increases.
> 5. As people saw inflation slowing, they came to expect less of it, which slowed it further.
>
> **Why this matters:** falling demand explains the shared cause of lower inflation and lost jobs. Expectations explain why the slowdown can last after output recovers.

> [!question] B. A new case  
> [Unverified] In the invented country of Meridia, inflation is 18%. The central bank raises its policy rate from 12% to 30%. Many wage contracts already promise 17% raises this year.
>
> 1. Predict the first-year effects on spending, jobs and inflation.
> 2. A minister says, "Announcing a 4% goal would have worked without any rate rise." Respond.
> 3. A drought now pushes food prices up sharply. What gets harder?

> [!check]- Answer & Why
>
> 1. [Inference] Lending and spending should weaken, and unemployment should rise. Inflation may fall only slowly, because the 17% raises keep firms' costs growing.
> 2. [Inference] A believed goal could lower the cost, but an announcement does not rewrite signed contracts or guarantee belief. A claim of zero cost needs expectations and price setting to adjust almost at once.
> 3. [Inference] The drought is a supply shock that shifts SRAS left, raising prices and lowering output together. Tightening further would restrain inflation but cost more jobs. Holding back would protect jobs in the short run but risk higher expected inflation.
>
> **Not knowable from the facts given:** the exact size or timing of any of these effects.

**Ready to move on?** You are if you can do both tasks without looking. If B is hard, return to Section 5, because shifting the two curves is the prerequisite for judging a new case.

---

### Retention Anchors

**Core ideas**

- **Mandate:** the goals the law gives the central bank.
- **Monetary tightening:** making money and credit dearer or scarcer to slow spending.
- **Output cost of disinflation:** production lost below potential while inflation is brought down.

**Causal chain**

[Inference] Tightening → less borrowing and spending → lower output and more unemployment → slower wage and price growth → lower expected inflation.

**Boundaries**

- Disinflation is slower price growth, not falling prices.
- [Inference] The output cost depends on how fast expectations and contracts adjust, so 1979–82 does not give a fixed price for every disinflation.
- [Inference] Supply shocks, such as energy price swings, can change inflation at the same time as policy does.
- The Fed's reserve-focused method was abandoned in October 1982. Tightening does not require that particular method. [stlouisfed](https://www.stlouisfed.org/publications/review/2021/01/14/managing-a-new-policy-framework-paul-volcker-the-st-louis-fed-and-the-1979-82-war-on-inflation)

**Next:** how a policy interest rate actually gets set.

## How a Policy Rate Actually Gets Set

## How a Policy Rate Actually Gets Set

### Advance Organizer

On 17 September 2019, a key US overnight interest rate jumped above the range the Federal Reserve (the US central bank) was aiming for. The Fed had not decided to raise it. Large tax payments and purchases of new government debt had pulled money out of the banking system, and cash for one-night loans ran short. The Fed responded by lending cash into the market.

So announcing a rate is not enough. A central bank needs **machinery** that keeps the market rate near its announcement.

**Where this fits:** ch04.it01 showed *why* a central bank might force rates up (Volcker accepted a recession to break inflation). This unit shows *how* a rate is steered. The next unit follows that rate outward toward prices.

**One-line refreshers**

- **Reserves (ch01.it03):** banks hold deposits at the central bank, called reserves, and use them to pay each other.
- **Volcker (ch04.it01):** from 1979 the Fed tightened hard enough to bring inflation down, at a large cost in output and jobs.

> [!question] Entry Prediction  
> A central bank pays banks 5.25% on money left with it overnight and charges 6.25% to lend to them overnight. Banks are currently lending to each other at 5.75%. The central bank then adds a **huge** amount of reserves to the system but leaves both of its own rates unchanged. Where does the bank-to-bank rate go?  
> **A.** It stays at 5.75% **B.** It falls toward 5.25% **C.** It falls toward 0% **D.** It rises toward 6.25%
>
> Commit to one and give a reason before reading on.

> [!check]- Answer & Why  
> **B.** Many banks now have spare reserves and few need to borrow, so lenders compete by accepting less. They stop near 5.25% because they can earn that at the central bank without lending to anyone. That is why C fails.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: two banks at closing time

It is late afternoon. After the day's customer payments:

- **Bank A** has ₱1 billion more reserves than it wants.
- **Bank B** is ₱1 billion short.

A can lend to B until tomorrow. The yearly interest rate on such a one-night, bank-to-bank loan is the **overnight interbank rate**.

The central bank also offers two "windows" that are open every day at posted rates:

- A **deposit window**: a bank may leave spare reserves there and earn 5.25%.
- A **lending window**: an eligible bank may borrow there at 6.25%, after handing over **collateral** (an asset the central bank can keep if the loan is not repaid).

**Worked example.** Interest rates are quoted per year, so one night earns about 1/360 of the yearly amount (a 360-day year keeps the arithmetic simple).

| Step | Calculation | Why it matters |
| --- | --- | --- |
| 1. A's fallback: deposit at central bank | $1{,}000{,}000{,}000 \times 0.0525 / 360 \approx$ ₱145,833 | A will not accept less from B |
| 2. B's fallback: borrow from central bank | $1{,}000{,}000{,}000 \times 0.0625 / 360 \approx$ ₱173,611 | B will not pay more to A |
| 3. Trade with each other at 5.75% | $1{,}000{,}000{,}000 \times 0.0575 / 360 \approx$ ₱159,722 | Both beat their fallback |

At 5.75%, A earns about ₱13,889 more than at the deposit window, and B pays about ₱13,889 less than at the lending window. Both have a reason to deal.

#### Representational: what happens outside the range?

| Rate on offer between banks | Bank A (has spare) | Bank B (is short) | Result |
| --- | --- | --- | --- |
| 5.00% | Deposits at central bank for 5.25% | Would love to borrow | No lender |
| 5.75% | Lends to B | Borrows from A | Trade happens |
| 6.50% | Would love to lend | Borrows from central bank at 6.25% | No borrower |

The deposit rate acts as a **floor** and the lending rate as a **ceiling**. The space between them is often called the **corridor**.

<!-- tapestry-visual:start id=ch04.it02.v1 -->
![A corridor with the central bank lending rate as ceiling and deposit rate as floor. The overnight rate sits near the floor, pushed down by abundant reserves.](Attachments/ch04_it02_v1.jpg)
*The floor and ceiling contain the overnight rate; plentiful reserves press it toward the floor.*
<!-- tapestry-visual:end id=ch04.it02.v1 -->

In the picture, **Ceiling: lending rate** and **Floor: deposit rate** are offers from the central bank, and the **Overnight interbank rate** moves between them. The arrow is only a metaphor. Nothing physically pushes the rate: many lenders chasing few borrowers bid it down. The walls can also leak, as you will see below.

#### The second lever: changing how many reserves exist

The central bank can change the total quantity of reserves by trading **securities** (tradable IOUs, such as government bonds) with the market. These trades are **open market operations**.

**Worked example: the central bank buys ₱50 billion of government bonds from Bank A.**

| Balance sheet | Change in assets | Change in liabilities |
| --- | --- | --- |
| Central bank | Bonds +₱50bn | Bank A's reserves +₱50bn |
| Bank A | Bonds −₱50bn, reserves +₱50bn | No change |

1. The central bank pays by **crediting** Bank A's reserve account: an electronic entry.
2. The system now holds more reserves. No banknote was needed.
3. More spare reserves means more willing lenders and fewer desperate borrowers.
4. The overnight rate tends to **fall**, but the floor still limits how far.

A sale does the reverse. A temporary version is a **repo** (a short loan made against a security, which reverses on an agreed date).

> [!question] Faded Example  
> The central bank **sells** ₱20 billion of bonds to banks. Fill in: (1) total reserves go ___; (2) the number of banks needing to borrow tends to go ___; (3) the overnight rate tends to move ___; (4) it should normally not move beyond the ___.

> [!check]- Answer & Why  
> (1) **Down**, because banks pay for the bonds with reserves. (2) **Up**, because more banks end the day short. (3) **Up**, because borrowers compete for fewer spare funds. (4) **Lending rate (ceiling)**, because an eligible bank with collateral can borrow from the central bank instead.

#### Abstract: the reserve market

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 360" role="img" aria-label="Reserve market corridor (svg_diagram)" font-family="sans-serif" font-size="13">  
<title>Reserve market corridor (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="360" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" fill="`#111111`" font-weight="bold">Overnight reserve market (svg_diagram)</text>  
<line x1="80" y1="310" x2="610" y2="310" stroke="`#111111`" stroke-width="1.5" />  
<line x1="80" y1="310" x2="80" y2="40" stroke="`#111111`" stroke-width="1.5" />  
<line x1="80" y1="90" x2="600" y2="90" stroke="`#b91c1c`" stroke-width="2" stroke-dasharray="7 4" />  
<line x1="80" y1="240" x2="600" y2="240" stroke="`#1d4ed8`" stroke-width="2" stroke-dasharray="7 4" />  
<text x="600" y="80" text-anchor="end" fill="`#b91c1c`">Ceiling: lending rate 6.25%</text>  
<text x="600" y="260" text-anchor="end" fill="`#1d4ed8`">Floor: deposit rate 5.25%</text>  
<path d="M90,92 L170,92 C250,92 250,238 370,238 L590,238" fill="none" stroke="`#111111`" stroke-width="3" />  
<text x="290" y="150" fill="`#111111`">Banks' demand for reserves</text>  
<line x1="200" y1="55" x2="200" y2="310" stroke="`#6b7280`" stroke-width="1.5" />  
<line x1="255" y1="55" x2="255" y2="310" stroke="`#6b7280`" stroke-width="1.5" />  
<line x1="480" y1="55" x2="480" y2="310" stroke="`#6b7280`" stroke-width="1.5" />  
<circle cx="200" cy="100" r="5" fill="`#111111`" />  
<circle cx="255" cy="165" r="5" fill="`#111111`" />  
<circle cx="480" cy="238" r="5" fill="`#111111`" />  
<text x="200" y="50" text-anchor="middle" fill="`#111111`">Scarce</text>  
<text x="262" y="50" text-anchor="middle" fill="`#111111`">Middle</text>  
<text x="480" y="50" text-anchor="middle" fill="`#111111`">Abundant</text>  
<text x="345" y="335" text-anchor="middle" fill="`#111111`">Quantity of reserves (open market operations move the vertical supply line) →</text>  
<text x="30" y="175" text-anchor="middle" fill="`#111111`" transform="rotate(-90 30 175)">Overnight rate</text>  
</svg>

This is a stylized model. Each vertical line is a possible **supply** of reserves, and the dot where it meets demand is the market-clearing overnight rate.

**Invariant rule** (for eligible banks, when the windows work smoothly):

$$
\text{deposit rate} \;\le\; \text{overnight interbank rate} \;\le\; \text{lending rate}
$$

- **Move both window rates** and the whole corridor moves.
- **Change the quantity of reserves** and the rate moves *within* the corridor.

### First-Principles Mechanism & Misconceptions

#### Why the bounds hold

Nobody knowingly takes a worse deal when a better one is open to them. The central bank can offer these better deals because it creates reserves itself: it cannot run out of its own currency to pay deposit interest or to lend against good collateral.

#### Which lever does the work?

| Situation | What holds the rate in place | How a rate increase is carried out |
| --- | --- | --- |
| Reserves kept **limited** | Quantity of reserves, adjusted often, within the corridor | Raise the window rates and keep reserves suitably limited |
| Reserves **abundant** | The deposit rate (rate sits at or near the floor) | Raise the deposit rate; no need to drain reserves first |

In the abundant case, adding or removing a modest amount of reserves barely changes the rate, because you are on the flat part of the demand line.

#### When the walls leak

- **Lenders without a deposit window.** An institution that cannot deposit at the central bank may accept *less* than the floor.
- **Borrowers who cannot or will not use the lending window.** Some lack access or collateral. Some fear that borrowing there signals trouble. They may pay *more* than the ceiling. In September 2019, one broad US overnight secured rate reached about 5.25% while the Fed's lending window for banks charged 2.75%.
- **Doubtful borrowers.** If lenders suspect a bank is insolvent, not merely short of cash, they charge it more or refuse.

#### Three misconceptions

**1. "The central bank dictates every interest rate."**

- *Predict:* if the overnight rate is 5.75%, must a five-year business loan be 5.75%?
- *Refute:* no. That loan lasts far longer, may default, and costs money to arrange and monitor.
- *Repair:* the central bank sets its own rates and steers a very short market rate. Other rates are negotiated. They are influenced by that anchor but not fixed by it.

**2. "The central bank changes rates by printing banknotes."**

- *Predict:* to lower the overnight rate, must the mint run faster?
- *Refute:* banks settle with each other in electronic reserves. The bond purchase above needed no paper.
- *Repair:* rates are steered by the **window rates** and, where relevant, the **quantity of reserves**. Banknotes are mainly supplied as the public asks for them.

**3. "Banks just lend out deposits, so more reserves automatically means more loans."**

- *Predict:* if reserves double, do loans double?
- *Refute:* a bank creates a deposit when it lends (loan-created deposit). It still needs enough capital, a creditworthy borrower who wants the loan, and a profit after funding costs.
- *Repair:* the policy rate affects the **price** at which banks can obtain reserves. It is one limit on lending, not an automatic multiplier.

### Contrasting Cases

**Case A: Philippines, December 2026 (move the corridor).** On 17 December, the Bangko Sentral ng Pilipinas (BSP) raised its Target Reverse Repurchase (RRP) Rate by 25 basis points to 5.75 percent, and the overnight deposit and lending facility rates to 5.25 percent and 6.25 percent. A basis point is 0.01 percentage point. The headline rate sits mid-corridor: it applies to a BSP operation that takes in banks' cash overnight against securities. These are the numbers used in this unit. [businessmirror](https://businessmirror.com.ph/2026/12/17/mb-delivers-25-bps-rate-hike-5th-this-year/)

**Case B: United States, September 2019 (quantity runs short).** Reserves were drained, overnight rates spiked, and the Fed lent cash through repos. It later bought short-term government debt to rebuild reserves.

**Case C: Sweden, September 1992 (ceiling raised to defend a peg).** A **peg** is a promise to hold a currency's exchange rate (its price in other money) at a set level. Traders were betting the Swedish krona would fall. The central bank raised its marginal lending rate to **500% a year**, making it very expensive to borrow krona and sell them. The peg was still abandoned that November. Controlling an overnight rate does not guarantee that the larger goal survives.

**Non-example: a legal cap on loan interest.** A law saying "no loan above 6.25%" *forbids* a higher price. A central bank lending window makes a higher price *pointless* for those who can use it, because a cheaper source is open. Only the second is a corridor.

|  | Corridor moved? | Reserve quantity central? | Main lesson |
| --- | --- | --- | --- |
| Philippines 2026 | Yes, up 0.25 points | Not the headline action | Announced window rates reposition the market |
| US 2019 | Not the initial fix | Yes | Scarcity can push rates out of bounds |
| Sweden 1992 | Ceiling raised drastically | Not the headline action | The lending rate can be used as a defence |
| Legal cap | No | No | A ban is not an incentive |

**Link to Volcker:** from 1979 the Fed aimed more at the *quantity* of reserves and let the overnight rate swing, reaching roughly 19% in 1981. Central banks today usually announce a target for the *price* (the rate) and arrange their tools around it.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain why an eligible bank has little reason to lend below the deposit rate or borrow above the lending rate.

> [!check]- Answer & Why  
> Lending below the deposit rate gives up a better return available at the central bank. Borrowing above the lending rate pays more than the central bank would charge. The argument depends on the bank having **access** to those windows and, for borrowing, acceptable collateral.

> [!question] 2. Discrimination  
> Reserves are very abundant and the overnight rate sits at the floor. The central bank wants it about 0.50 points higher. Which action does this most directly?  
> **A.** Print fewer banknotes  
> **B.** Raise the lending rate only  
> **C.** Raise the deposit rate by 0.50 points (and keep the ceiling above it)  
> **D.** Sell a small amount of bonds

> [!check]- Answer & Why  
> **C.** The floor is what is holding the rate. **A** confuses paper cash with the steering tool. **B** raises a ceiling that the market is not touching. **D** removes too little to leave the flat part of the demand line.

> [!question] 3. Novel transfer  
> Before Christmas, households withdraw a very large amount of cash. Reserves were already limited. Banks obtain the notes from the central bank and pay with reserves. What happens to the overnight rate if the central bank does nothing, and what could it do to hold the rate steady?

> [!check]- Answer & Why  
> Reserves **fall**, so more banks are short and the rate tends to **rise** toward the ceiling. The central bank can add reserves by lending against securities (a repo) or buying securities. Here more banknotes go out while market rates tend to **rise**, which contradicts the idea that "printing money" is how rates get lowered.

> [!question] 4. Spiral link (ch01.it04)  
> A central bank adds reserves, and the overnight rate falls to the floor. A colleague says, "Banks can now lend without limit." Evaluate the claim.

> [!check]- Answer & Why  
> It is false. Reserves are only one consideration. **Capital requirements** limit how much risk a bank can carry, lending needs **creditworthy demand**, and each loan must be expected to pay for its funding, costs and default risk. A floor rate above zero also means reserves can earn something by sitting still.

### Retention Anchors

**Primitives**

- **Overnight interbank rate:** the price of a one-night loan of reserves between banks.
- **Deposit floor and lending ceiling:** central bank offers that bound what eligible banks will accept or pay.
- **Open market operations:** central bank securities trades that change the quantity of reserves.

**Causal edges**

```mermaid
flowchart LR
    D["Window rates changed"] --> C["Corridor moves"]
    O["Open market operations"] --> Q["Reserve quantity changes"]
    Q --> P["Pressure within corridor"]
    C --> R["Overnight interbank rate"]
    P --> R
```

**Refuted**

- The central bank does **not** dictate every interest rate.
- Rate changes do **not** mainly work through printing banknotes.
- More reserves do **not** automatically become more loans.

## From Policy Rate to Prices: Transmission Channels

## From Policy Rate to Prices: Transmission Channels

### Advance Organizer

You have seen **how a central bank holds the overnight rate in place**: what it pays on deposits sets a floor, and what it charges for loans sets a ceiling.

That leaves a puzzle. The policy rate applies to very short loans, mostly between banks. How can changing it affect whether a family buys a house, or how fast bread prices rise?

The answer is called **monetary transmission**: the chain of cause and effect from the central bank's decision to spending, output and inflation. This unit follows four routes, or *channels*.

Two refreshers:

- **IOUs over time:** borrowers pay interest, may need to **roll over** debt (replace an old loan with a new one), and may **default** (fail to pay).
- **Aggregate demand and supply:** total planned spending and total production plans together determine output and the price level.

> [!question] Entry Prediction  
> Priya is taking out no new loans. She has a job, a home loan whose interest rate is fixed, and a **bond** (an IOU that can be sold to someone else). Her bond pays $103 one year from now. She bought it for $100 when the one-year interest rate was 3%.
>
> That rate now jumps to 5%.
>
> 1. If she sells the bond today, will she get more than $100, less, or exactly $100?
> 2. Can the rate rise affect her in any other way?

> [!check]- Answer & Why
>
> 1. **Less, about $98.10.** A buyer can now lend $100 elsewhere and get $105 next year, so nobody will pay $100 for a promise of only $103.
> 2. **Yes.** Her employer may find borrowing costlier, banks may lend less to her employer's customers, and her next pay rise may be smaller if people expect lower inflation. Her fixed loan payment stays the same, but that is only one link to the rate.

### Intuition to Formalism (Concreteness Fading)

#### A concrete episode: the United States, 2022–2023

Inflation in consumer prices reached about 9% in mid-2022. The US central bank, the Federal Reserve, raised its policy rate range from 0–0.25% in March 2022 to 5.25–5.50% by July 2023.

The effects showed up in several places:

- **Home loans.** The typical rate on a new 30-year home loan went from about 3% to above 7%. On a $300,000 loan, the monthly payment at 3\% is about $1,265. At 7% it is about $1,996. This is the **borrowing-cost channel**: borrowing costs more and saving pays more, so people choose to spend less.
- **Asset values.** Market prices of existing bonds fell sharply. This is the **asset-price channel**: a change in rates changes what things people already own are worth.
- **Bank lending.** Surveys showed US banks making it harder to get loans. This is the **bank-credit channel**: banks become less willing to lend.
- **Beliefs.** The Federal Reserve stressed that it would bring inflation down. To the extent people believed this, they had less reason to build large price and wage rises into their plans. This is the **expectations channel**.

Inflation fell to roughly 3% by mid-2023. Do not credit all of that fall to higher rates, because disrupted supplies were also recovering.

#### Why an existing bond loses value when rates rise

Priya's bond promises a fixed $103. The promise does not change when rates change. What changes is the alternative open to a buyer.

A buyer will pay only the amount that, lent at today's rate, would grow into $103. So with price $P$ and interest rate $i$ (written as a decimal):

$$
P \times (1+i) = 103 \quad\Longrightarrow\quad P = \frac{103}{1+i}
$$

At 3%, $P = 103/1.03 = 100$. At 5%, $P = 103/1.05 \approx 98.10$.

For a single payment $F$ arriving in $n$ years, compound growth gives:

$$
P = \frac{F}{(1+i)^n}
$$

A higher $i$ means a bigger number on the bottom, so a **lower price**. Waiting longer makes the effect larger:

| Bond (single payment) | Price at 3% | Price at 5% | Change in price |
| --- | --- | --- | --- |
| Pays $103.00 in 1 year | $100 | $98.10 | about −1.9% |
| Pays $134.39 in 10 years | $100 | $82.51 | about −17.5% |

The 10-year holder is stuck with the old, lower return for much longer, so buyers demand a much bigger discount. (This assumes the rate for each length of loan rises by the full 2 percentage points.)

#### The picture: four channels, connected

```mermaid
flowchart TD
    P["Central bank raises policy rate"]
    P --> B["Borrowing-cost channel: borrowing costs more, saving pays more"]
    P --> A["Asset-price channel: bonds, shares, houses worth less"]
    P --> C["Bank-credit channel: banks less willing to lend"]
    P --> E["Expectations channel: people expect weaker spending and lower inflation"]
    A -.->|"weaker collateral and bank capital"| C
    B --> D["Aggregate demand lower than otherwise"]
    A --> D
    C --> D
    E --> D
    D --> Y["Output lower, unemployment higher than otherwise"]
    Y --> I["Inflation lower than otherwise"]
    E --> W["Smaller planned price and wage rises"]
    W --> I
```

**Collateral** is property a lender can take if the borrower does not repay, such as a house. When its price falls, the lender is less protected.

#### The abstract rule

**Other things equal, a higher policy rate makes aggregate demand lower than it would otherwise have been. That lowers output and inflationary pressure. Expectations can also act on price-setting directly.** A rate cut pushes each link the opposite way.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 440 300" role="img" style="max-width:440px;width:100%;height:auto;font-family:sans-serif;font-size:13px">  
<title>A policy-rate rise shifts aggregate demand left (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1.5" fill="none"><path d="M60 25 V250 H405" /></g>  
<line x1="90" y1="230" x2="360" y2="60" stroke="`#d97706`" stroke-width="3" />  
<line x1="150" y1="50" x2="370" y2="220" stroke="`#2563eb`" stroke-width="3" />  
<line x1="80" y1="50" x2="300" y2="220" stroke="`#2563eb`" stroke-width="3" stroke-dasharray="8 5" />  
<g stroke="currentColor" stroke-dasharray="3 4" fill="none" opacity="0.6"><path d="M60 128 H251 V250" /><path d="M60 153 H213 V250" /></g>  
<circle cx="251" cy="128" r="4" fill="currentColor" />  
<circle cx="213" cy="153" r="4" fill="currentColor" />  
<path d="M181 80 H128 M128 80 l9 -5 M128 80 l9 5" stroke="currentColor" stroke-width="1.5" fill="none" />  
<g fill="currentColor">  
<text x="10" y="18">Price level</text>  
<text x="300" y="290">Real GDP (output)</text>  
<text x="362" y="58">Supply</text>  
<text x="372" y="222">AD before</text>  
<text x="294" y="238">AD after</text>  
<text x="38" y="125">P1</text>  
<text x="38" y="163">P2</text>  
<text x="246" y="267">Y1</text>  
<text x="200" y="267">Y2</text>  
</g>  
</svg>

*(svg_diagram)* The demand part of the story: weaker spending moves the economy from (Y1, P1) to (Y2, P2). In a growing economy with rising prices, read this as *slower growth and lower inflation than otherwise*. It need not mean that prices actually fall. The diagram leaves out any direct effect of expectations on the supply curve.

#### Worked example: one decision, traced completely

The invented country of Norvale raises its policy rate from 3% to 5%. Assume other loan rates rise by the same 2 points.

| Step | What happens | Why it happens |
| --- | --- | --- |
| **Borrowing cost** | Lina's $50,000 oven loan goes from 6\% to 8\%, so yearly interest goes from $3,000 to $4,000. The oven adds $3,500 a year before interest, so she cancels. | The project paid for itself at the old rate but not at the new one. |
| Same channel, existing debt | Dev owes $200,000 at a **variable rate** (one that resets as market rates change). Yearly interest goes from $10,000 to $14,000. He spends less. | He borrowed long ago, yet has $4,000 less each year for other things. |
| **Asset price** | Ana's 10-year bond falls from $100 to $82.51. She puts off a holiday. | Her net worth is lower. |
| **Bank credit** | Harbor Bank's bonds lose value and more borrowers look likely to default. It demands more collateral and rejects some firms. | Losses thin its capital, and each new loan looks riskier. |
| **Expectations** | Employers and unions who expected 6% inflation now expect 4% and agree smaller wage rises. | They believe the central bank will succeed, so they need less protection against rising prices. |

Cancelled ovens and holidays are lost sales for someone else. That person's income falls and they spend less too, which is the spending multiplier at work.

#### Faded example: now a rate cut

Norvale later cuts the policy rate from 5% to 4%. The first step is done for you.

- **Borrowing cost:** Dev's loan rate falls 1 point, saving him $2,000 a year, so he can spend more.

> [!question] Complete the other three
>
> 1. **Asset price:** A bond pays $105 in one year. Find its price before and after the cut.
> 2. **Bank credit:** What happens to banks' willingness to lend, and why?
> 3. **Expectations:** What might firms now do with their price plans?

> [!check]- Answer & Why
>
> 1. $105/1.05 = 100$ before and $105/1.04 \approx 100.96$ after. A fixed payment is worth more when the alternative return is lower.
> 2. It tends to rise. Higher asset values support capital and collateral, and cheaper payments make default less likely.
> 3. If they expect stronger spending and somewhat higher inflation, they may plan larger price rises. This depends on how they read the cut. If they read it as a sign of serious trouble, they may become more cautious instead.

### First-Principles Mechanism & Misconceptions

#### Why one short-term rate reaches so far

A bank that can earn a safe return at the central bank will not normally lend to a risky borrower for less. Savers and investors compare returns in the same way. So a higher policy rate raises the bar for many other loans and assets.

Rates on longer loans also depend on where people expect the policy rate to be in future. A decision that was widely expected may therefore be reflected in loan rates and asset prices *before* it is announced. US home loan rates started rising before the first increase in March 2022.

**Boundary conditions.** The strength of each channel varies:

- Variable-rate debt passes a change on to existing borrowers. Fixed-rate debt shields them until they roll over or move.
- Savers earn more when rates rise, which offsets part of the effect. Spending usually still falls, partly because borrowers tend to have a higher marginal propensity to consume than savers.
- The expectations channel depends on trust. Without it, people may keep raising prices whatever is announced.
- Rate rises work against inflation largely by restraining demand. They cannot grow more wheat or pump more oil. Against cost-push inflation, the price of lower inflation can be lost output.

These four are not a complete list. The value of a country's currency is another route, left outside this unit.

#### Misconception 1: "Rate changes matter only to new borrowers"

> [!question] Predict  
> Tom owes nothing and plans to borrow nothing. He works for a company that builds new houses. Is he safe from a rate rise?

> [!check]- Answer & Why  
> **Refute:** No. Fewer buyers can afford new loans, so the builder sells fewer houses and may cut Tom's hours.
>
> **Repair:** One person's spending is another's income. A rate change reaches new borrowers, holders of variable-rate or rolled-over debt, savers, asset owners, and people whose jobs depend on any of these.

#### Misconception 2: "A rate decision works through one channel"

> [!question] Predict  
> Suppose every existing loan in a country has a fixed rate, and nobody was planning a new one. Would a rate rise do nothing?

> [!check]- Answer & Why  
> **Refute:** No. Asset prices can still fall, banks holding those assets can become more cautious, and expectations can shift.
>
> **Repair:** The channels run side by side and feed each other. Blocking one weakens transmission without necessarily stopping it.

#### Misconception 3: "Banks just lend out deposits, so higher rates that attract savers mean more loans"

> [!question] Predict  
> Banks start paying savers more. Does that hand the banking system a bigger pile of money that it then lends?

> [!check]- Answer & Why  
> **Refute:** A bank creates a new deposit when it makes a loan. Moving savings from one bank to another does not create a new pile for the whole system.
>
> **Repair:** Deposits matter to each bank as a source of funding and reserves, and their cost affects profit. Lending depends on creditworthy demand, expected profit, risk and capital. A rate rise can weaken all of these.

### Contrasting Cases

The first two cases look alike because a loan does not happen in either. Ask **who says no**.

| Case | What you observe | Classification | Deciding feature |
| --- | --- | --- | --- |
| A | A café owner sees the new loan rate and drops her plan to expand. | Borrowing cost | The **borrower** says no because of the price. |
| B | A café owner will pay the new rate, but the bank now refuses her. | Bank credit | The **bank** says no. |
| C | A family cuts spending after the market value of its bonds falls. | Asset price | No loan is involved; net worth changed. |
| D | A retailer plans a smaller price rise because it expects lower inflation. | Expectations | A belief about the future changes a price today. |
| Non-example | A family cuts spending after the government raises income tax. | Not monetary transmission | Demand falls, but the cause is a tax decision. |

In supply-and-demand terms, case A is a movement along the demand curve for loans: the price changed. Case B is a shift in the supply of loans: at the same rate, the bank offers less.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> A bond pays $1,040 in one year. The one-year rate rises from 4% to 7%. Find both prices and explain the change without relying on the formula.

> [!check]- Answer & Why  
> The prices are $1040/1.04 = 1000$ and $1040/1.07 \approx 971.96$.
>
> A buyer can now get a better return elsewhere. The old bond's payment cannot rise, so its price must fall until buying it earns the same 7%, assuming equal risk.

> [!question] 2. Discrimination  
> Classify each case:
>
> - (a) A couple puts off buying a car because the new monthly payment is too high.
> - (b) A builder accepts the higher rate, but the bank demands collateral he does not have.
> - (c) A supermarket chain trims planned price rises because it expects inflation to slow.
> - (d) A factory cuts output because a flood destroyed its supplier.

> [!check]- Answer & Why
>
> - (a) **Borrowing cost:** the buyers choose not to borrow at that price.
> - (b) **Bank credit:** the lender tightens its terms.
> - (c) **Expectations:** beliefs change price-setting directly.
> - (d) **Not transmission:** this is a supply disruption, with no central-bank decision in the causal chain.

> [!question] 3. Novel transfer  
> Borealia's central bank cuts its rate from 5% to 3%. Most home loans have variable rates. Banks have just suffered large losses and barely meet their capital requirements. Trace all four channels. Which one is likely to be weakened, and what follows for demand and inflation?

> [!check]- Answer & Why
>
> - **Borrowing cost:** payments on existing and new loans tend to fall, supporting spending.
> - **Asset price:** bond, share and house prices tend to rise, improving net worth and collateral.
> - **Bank credit:** this is the weakened channel. Thin capital can stop banks expanding loans even when funding is cheaper.
> - **Expectations:** confidence may improve, or the cut may be read as bad news.
>
> Demand and inflation will tend to be higher than without the cut, though weak bank lending limits the boost. A rise is not guaranteed if other things worsen at the same time.

> [!question] 4. Spiral link: loans, money and Silicon Valley Bank  
> (a) How can a rate rise slow the growth of broad money without the central bank taking anyone's deposit?
>
> (b) Silicon Valley Bank failed in 2023. How does the bond-price rule help explain why it was short of both cash and value?

> [!check]- Answer & Why  
> (a) Fewer new loans means fewer new deposits are created, while repayment of old loans continues to destroy money. If new lending slows enough relative to repayment, broad money can even shrink.
>
> (b) The bank held many long-term bonds bought when rates were low. Rising rates cut their market value. When depositors withdrew, it needed cash and sold bonds at a loss. That revealed the damage to its capital and helped trigger a much larger run. The problem of **value** made the problem of **cash** far worse.

### Retention Anchors

**Primitives**

- **Borrowing-cost channel:** the price of borrowing and the reward for saving change.
- **Asset-price channel:** the value of what people already own changes.
- **Bank-credit channel:** banks' willingness to lend changes.
- **Expectations channel:** beliefs about the future change spending, wages and prices today.

**Causal edges**

- Rate up → borrowing costlier and saving more rewarding → demand restrained.
- Rate up → asset prices down → weaker net worth, collateral and bank capital.
- Banks more cautious → fewer loans → fewer new deposits → demand restrained.
- Lower demand → lower output and inflation than otherwise.
- Lower expected inflation → smaller price and wage rises.
- Bond with a fixed payment: rate up → price down, usually by more when payment is further away.

**Refuted misconceptions**

- Rate changes reach far beyond people taking new loans.
- There are several connected channels, not one.
- Banks do not simply pass depositors' money on to borrowers.

## Real Rates, Policy Stance, and Long Lags

## Real Rates, Policy Stance, and Long Lags

### Advance Organizer

**Where this sits.** You have traced how a change in the policy interest rate reaches prices. This unit answers two questions that come first and last in that chain: *is the rate actually pressing on the brake?* and *when will we see the result?*

**Three tools you bring:**

- **Real values:** a money amount means little until you adjust it for what prices have done.
- **Wage–price expectations:** the inflation people expect gets built into the wages and prices they set now.
- **Transmission channels:** the policy rate reaches spending through borrowing costs, asset prices, bank credit and expectations.

**The problem solved.** A headline says, "Central bank raises rate to 15%." Another says, "Inflation still high despite hikes." Neither tells you whether policy is too weak, too strong, or about right. By the end you can work that out.

> [!question] Entry Prediction  
> Country A has a policy rate of 15%, and people expect 20% inflation over the next year. Country B has a policy rate of 3%, and people expect 0% inflation.
>
> 1. Which central bank is squeezing borrowers harder?
> 2. Country B raised its rate four months ago and inflation has not moved. Has the increase failed?
>
> Write down an answer and one reason for each before opening the box.

> [!check]- Answer & Why
>
> 1. **B, assuming the two economies are otherwise similar.** A borrower in A repays 15% more money, but each unit of that money buys much less. After inflation, the borrower repays about 4% *less* purchasing power. A borrower in B repays about 3% *more*.
> 2. **You cannot tell yet.** Rate changes take many months to work through spending and then prices. Four months of unchanged inflation is what you might see even if the increase is working.

---

### Concrete-to-Abstract Model

#### Episode 1: an 11% return that earned nothing

The United States in 1979 had **stagflation** pressures: high inflation alongside a weakening economy. The US central bank, the Federal Reserve ("the Fed"), had a policy rate averaging about 11.2%. Consumer prices rose about 11.3% on average that year.

Suppose you could lend $100 for a year at that rate:

|  | Start of year | End of year |
| --- | --- | --- |
| Your money | $100.00 | $111.20 |
| Cost of the same basket of goods | $100.00 | $111.30 |
| Baskets you can buy | 1.000 | about 0.999 |

The rate looked enormous, yet the lender gained no purchasing power and the borrower gave none up.

The **real interest rate** is the interest rate measured in purchasing power: what you gain by lending, or give up by borrowing, after inflation.

$$
1+r=\frac{1+i}{1+\pi^e} \qquad\text{or, roughly,}\qquad r \approx i-\pi^e
$$

Here $r$ is the real rate, $i$ is the **nominal** rate (the one printed on the contract), and $\pi^e$ is expected inflation.

- **Why *expected* inflation?** People decide to borrow *today*, before next year's prices are known. Their decision rests on what they think will happen.
- **Expected versus realized.** Using actual inflation afterwards tells you how the deal turned out. It can differ from what people thought they were agreeing to.
- **Measurement.** Expected inflation cannot be observed directly. It is estimated, for example from surveys of households, firms and forecasters.
- **Shortcut warning.** Subtraction works well when both numbers are small. At high inflation, use the division formula.

#### Episode 2: a high rate that was very loose

Turkey's central bank cut its policy rate from 19% to 14% in late 2021, and inflation then surged, passing 80% on a 12-month basis in the autumn of 2022.

A 14% rate would be severe in an economy with 2% inflation. Now assume, cautiously, that people in Turkey in 2022 expected only 40% inflation, far below what was then occurring:

$$
r=\frac{1.14}{1.40}-1\approx -18.6\%
$$

Borrowing to buy goods before their prices rose was very attractive. The nominal rate was high and the real rate was deeply negative.

#### The benchmark: the neutral rate

A real rate of 2% is neither high nor low until you compare it with something.

The **neutral rate**, written $r^*$, is the real interest rate that neither pushes spending above the economy's potential output nor pulls it below. It is the point where the central bank is pressing neither accelerator nor brake.

| Comparison | Policy stance | Pressure on demand |
| --- | --- | --- |
| $r > r^*$ | **Tight** (restrictive) | Holds spending down |
| $r = r^*$ | **Neutral** | No push either way |
| $r < r^*$ | **Loose** (expansionary) | Pushes spending up |

The neutral rate is **estimated, never observed**. It can drift as households' wish to save, firms' investment opportunities and the economy's growth change. Honest analysts use a range.

**Back to Volcker.** You saw that Volcker broke inflation at a high cost in output and jobs. The real rate shows how hard the brake was pressed. Using actual inflation as a rough stand-in for expected inflation:

| Year (average) | Policy rate | Inflation | Real rate |
| --- | --- | --- | --- |
| 1979 | 11.2% | 11.3% | about 0% |
| 1981 | 16.4% | 10.3% | about +5.5% |

Borrowing went from costing roughly nothing in purchasing power to being very expensive. Fewer households and firms wanted new loans. Since lending creates deposits, fewer new loans also meant slower creation of money. Spending fell, and a deep recession accompanied the fall in inflation.

#### The delay: policy lags

A **policy lag** is the time between a problem appearing and policy's effect on it being felt. A central bank can change its rate at a single meeting. The long part comes afterwards:

- Many existing loans keep their old rate until they are rolled over.
- Building projects already under way usually get finished.
- Lower spending reduces output first, then hiring, then wage and price increases.

A common rough guide is about a year for much of the effect on output and one to two years for inflation. Estimates vary widely, which is why the lags are often called "long and variable."

Picture a shower with a very long pipe from the heater. You turn the tap toward hot, feel nothing, and turn it further. Then all those turns arrive together.

<!-- tapestry-visual:start id=ch04.it04.v1 -->
![A person in a cool shower turns the hot tap further while a surge of hot water is still travelling through a long pipe toward the shower head.](Attachments/ch04_it04_v1.jpg)
*The bather turns the tap again because the earlier turns have not yet arrived.*
<!-- tapestry-visual:end id=ch04.it04.v1 -->

**How the picture maps.** Turning toward hot stands for raising the rate. The "heat" is the braking force on spending, so a scalding means an unnecessary recession. What the bather feels stands for today's economic data, and the water in the pipe is policy that has been decided but not yet felt.

**Where it breaks.** A shower's delay is fairly constant, and you know which temperature you want. An economy's delay varies, its neutral setting is uncertain, and other shocks change the water on the way. Some effects also arrive early, since asset prices and expectations can react as soon as a decision is announced.

#### The whole structure

```mermaid
flowchart TD
    I["Nominal policy rate"] --> R["Real rate"]
    E["Expected inflation"] --> R
    R --> S{"Compare with neutral rate"}
    N["Neutral rate (estimated)"] --> S
    S -->|"above: tight"| D["Spending slows"]
    S -->|"below: loose"| U["Spending speeds up"]
    D -->|"after a lag"| O["Output gap and inflation change"]
    U -->|"after a lag"| O
    O -->|"data the central bank reads"| I
    O --> E
```

**The invariant:** judge the *stance* from the real rate relative to neutral. Judge the *results* only after allowing for the lag.

One consequence follows. If the nominal rate stays fixed while expected inflation falls, the real rate rises. Policy gets tighter without any new decision.

---

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: the same hiking campaign, two verdicts

The Fed began raising its rate from near zero in March 2022. Judge the stance at two dates. Take the neutral real rate as about 0.5%, in line with Fed officials' long-run estimate at the time (a 2.5% nominal rate minus their 2% inflation target). Expected inflation figures are rounded survey readings for the year ahead.

| Step | July 2022 | July 2023 | Why this step |
| --- | --- | --- | --- |
| 1. Nominal rate | about 2.4% | about 5.4% | Start with what was announced |
| 2. Expected inflation | about 5% | about 3.5% | Borrowers care about future prices |
| 3. Real rate, $i-\pi^e$ | about −2.6% | about +1.9% | Convert to purchasing power |
| 4. Real minus neutral | about −3.1 points | about +1.4 points | A level needs a benchmark |
| 5. Stance | **Still loose** | **Tight** | The sign gives the direction |

In July 2022 the rate had already risen quickly, yet it was still encouraging spending. *Raising* a rate and *being tight* are different things: one is a change, the other a level compared with neutral.

US consumer price inflation fell from about 9% in mid-2022 to about 3% in mid-2023. Do not credit all of that to the rate increases. Easing supply disruptions and lower energy prices also contributed, and the size of each contribution is debated.

#### Worked Example 2: how lags produce overshooting

This is a deliberately simplified economy. The output gap starts at +2% (output above potential). Let $x$ be the real rate minus neutral. Each point of $x$ lowers the gap by 0.5 points, **three quarters later**:

$$
\text{gap}_t = 2 - 0.5\,x_{t-3}
$$

**Step 1: find the right dose.** Closing a gap of 2 requires $0.5x=2$, so $x=4$.

**Step 2: compare two central banks.** The patient one sets $x=4$ and waits. The impatient one adds 2 points every quarter for as long as the economy still looks hot.

| Quarter | Patient $x$ | Patient gap | Impatient $x$ | Impatient gap |
| --- | --- | --- | --- | --- |
| 1 | 4 | +2 | 2 | +2 |
| 2 | 4 | +2 | 4 | +2 |
| 3 | 4 | +2 | 6 | +2 |
| 4 | 4 | 0 | 8 | +1 |
| 5 | 4 | 0 | 8 (holds) | 0 |
| 6 | 4 | 0 | starts cutting | **−1** |
| 7 | 4 | 0 | keeps cutting | **−2** |

**Step 3: explain the overshoot.** By quarter 3 the impatient bank had already set more than the needed 4 points, but the data could not show it. When the gap finally reached zero, more braking was still in the pipe. Cutting in quarter 6 cannot change quarters 6 or 7.

Real central banks do not know the right dose or the exact lag, so "set it and wait" is not automatically safe. They need forecasts, and they revise as evidence arrives.

#### Faded Practice

> [!question] Your turn  
> Rates have been neutral until now. The output gap is +0.5% and inflation is above target. A committee proposes a policy rate of 7%. Expected inflation is 3% and the neutral real rate is 1%. Use the toy rule: each point above neutral lowers the gap by 0.5 points, three quarters later. Assume no other shocks.
>
> - Step 1 (done for you): the real rate is about $7-3=4\%$.
> - Step 2: the stance is ______.
> - Step 3: the output gap three quarters from now will be ______.
> - Step 4: the nominal rate that would bring that gap to zero is ______.

> [!check]- Answer & Why
>
> - **Step 2:** tight, 3 points above neutral. Stance is the real rate minus the neutral rate.
> - **Step 3:** $0.5-0.5(3)=-1.0\%$. The proposal would turn a slightly hot economy into one producing below potential.
> - **Step 4:** closing a +0.5 gap needs $x=1$, so a real rate of 2% and a nominal rate of about **5%**, if expected inflation stays at 3%.
>
> The economy being hot *today* does not show that more braking is better. The dose has to fit where the economy will be when the effect arrives.

#### Misconception Repair

**"A high nominal rate means tight policy."**  
The nominal rate counts money, while borrowing decisions depend on purchasing power. Turkey's 14% was very loose, and a 3% rate with zero expected inflation can be tight. Always ask for expected inflation and an estimate of neutral.

**"Inflation is still high a few months after the hikes, so they have failed."**  
Three things can make working policy look ineffective:

1. **The lag.** Spending, hiring and price-setting have not finished adjusting.
2. **Backward-looking data.** Inflation over the past 12 months includes price rises from before the policy could have acted.
3. **Other shocks.** A jump in energy costs can raise inflation while tight policy is restraining demand.

The hikes might still be too small. To check, ask whether the real rate is above neutral and whether faster-reacting signs, such as new lending, home sales and expected inflation, are moving in the expected direction.

---

### Exit Check (Production & Transfer)

> [!question] A. Explain the mechanism  
> In three to five sentences, explain why a central bank that keeps raising rates until inflation is back on target is likely to go too far.

> [!check]- Answer & Why  
> A strong answer links these steps: rate changes affect spending with a delay, and affect inflation with a longer one. Today's inflation therefore reflects conditions set up partly by *earlier* policy. When inflation finally reaches target, the more recent increases have not yet had their full effect. They go on reducing spending, so output can fall below potential and inflation can drop below target.
>
> The key idea is **effects already in the pipe**. "Rates were raised a lot" does not explain overshooting without the delay.

> [!question] B. A new case  
> Six months ago, a country's policy rate was 4% and expected inflation was 8%. The rate is now 10% and expected inflation is 5%. Inflation over the past 12 months has risen from 8% to 8.5%. New bank lending has fallen sharply. Economists put the neutral real rate somewhere between 0.5% and 3%.
>
> A minister says, "The increases have done nothing. Raise the rate to 14% now." Evaluate this claim. Calculate the real rate then and now, judge the stance, and name the risk on each side.

> [!check]- Answer & Why  
> **Real rates.** Then: $1.04/1.08-1\approx-3.7\%$. Now: $1.10/1.05-1\approx+4.8\%$. The real rate has risen about 8.5 points, more than the 6-point nominal increase, because expected inflation also fell.
>
> **Stance.** Then loose, now tight. Since 4.8% exceeds even the top neutral estimate of 3%, the verdict survives the uncertainty.
>
> **The claim.** "Done nothing" is not supported. Lending and expected inflation have already moved the way tight policy would predict. The 12-month figure looks backward, and six months is short compared with the usual lags.
>
> **Risk of raising to 14%.** With expectations at 5%, the real rate would be about 8.6%. Added to effects still to come, this could cause an unnecessarily deep recession.
>
> **Risk of easing too soon.** Actual inflation is still 8.5%. If expected inflation climbs again, the real rate falls and wage and price setting could reignite inflation.
>
> **A defensible judgment:** hold or move cautiously, and watch expected inflation, lending, jobs and wages. A renewed rise in expectations or evidence of a new demand surge would strengthen the case for another increase.

---

### Retention Anchors

**Core primitives**

- **Real interest rate:** the interest rate in purchasing power, $r\approx i-\pi^e$.
- **Neutral rate:** the estimated real rate that neither boosts nor restrains demand.
- **Policy lag:** the delay before a policy decision shows up in spending, jobs and prices.

**Causal edges**

- Real rate above neutral → less borrowing and spending → lower output gap → lower inflation pressure, all with delays.
- Expected inflation falls while the nominal rate is unchanged → real rate rises → policy tightens.
- Reacting only to today's data while effects are still coming → overshooting.

**Boundary conditions**

- Use the division formula when inflation or interest rates are high.
- Expected inflation and the neutral rate are estimates, so check whether your verdict changes across a plausible range.
- "Tight" describes pressure on demand. It does not guarantee that inflation will fall, because other shocks can push the opposite way.
- Waiting is not the same as ignoring new evidence.

**One-line check for any rate decision:** *What is the real rate, where is neutral, and what is still in the pipe?*

## At the Lower Bound: Quantitative Easing and Tightening

## At the Lower Bound: Quantitative Easing and Tightening

### Advance Organizer

**Where you are.** In Chapter 4 you have seen how a central bank moves its policy rate, and how that move travels to borrowing costs, asset prices, bank credit and expectations.

**Two refreshers:**

- **What limits bank lending (ch01.it04):** bank capital, capital rules, creditworthy borrowers who want loans, and whether a loan earns more than it costs.
- **How a policy rate gets set (ch04.it02):** the rate paid on reserves acts as a floor, and the central bank's lending rate acts as a ceiling, for overnight borrowing between banks.

**The problem.** In a deep recession the central bank cuts its rate, then cuts again, and runs out of room while spending is still too weak. What can it do next?

**Three new terms:**

- **Effective lower bound:** the lowest level to which a policy rate can usefully be cut.
- **Quantitative easing (QE):** large-scale central-bank purchases of assets, paid for with newly created reserves, to loosen financial conditions.
- **Quantitative tightening (QT):** shrinking that stock of assets, which removes reserves.

One everyday word also matters. A **bond** is a tradeable IOU that promises fixed future payments. A **government bond** is one issued by a government (in the UK it is called a **gilt**).

> [!question] Entry Prediction  
> A central bank buys £100 million of government bonds from a pension fund at the market price. What happens immediately?
>
> A. Households receive £100 million in new banknotes.  
> B. The pension fund becomes £100 million richer.  
> C. Bank reserves and bank deposits each rise by £100 million, and no one's net worth changes.  
> D. Reserves rise by £100 million, so bank loans rise by several times that amount.

> [!check]- Answer & Why  
> **C.** The pension fund gives up a bond worth £100 million and receives a deposit worth £100 million. It holds a different asset, not more wealth. Its bank gains £100 million of reserves and owes £100 million more in deposits. No loan has been made and no banknote printed.

---

### Concrete-to-Abstract Model

#### The episode: Britain, March 2009

In the middle of a financial crisis and recession, the Bank of England cut its policy rate to 0.5%. It judged that further cuts would do little, but the economy still needed support. It announced an initial £75 billion of asset purchases.This was QE, adopted with the policy rate at its effective lower bound, and the Bank's holdings eventually peaked at £895 billion around the start of 2022. [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-governor-to-the-chancellor---apf.pdf)

#### Why is there a lower bound?

Banknotes pay 0%. If banks charged savers a deeply negative rate, many would move into cash. If banks could not pass negative rates on to savers, their earnings would be squeezed, which could discourage lending.

The bound is therefore **near** zero but not exactly zero. The euro area and Switzerland, among others, have run slightly negative policy rates. "Effective" means the practical limit, which differs across economies.

#### Trace the purchase

The pension fund has no account at the central bank, so its commercial bank (Bank A) stands in the middle.

```mermaid
flowchart LR
    PF["Pension fund<br/>Bonds −100<br/>Deposit +100"]
    CB["Central bank<br/>Asset: bonds +100<br/>Liability: reserves +100"]
    BK["Bank A<br/>Asset: reserves +100<br/>Liability: deposit +100"]
    PF -->|"1. hands over bonds"| CB
    CB -->|"2. creates reserves"| BK
    BK -->|"3. credits a deposit"| PF
```

| Who (£ million) | Assets | Liabilities | Change in net worth |
| --- | --- | --- | --- |
| Central bank | Bonds +100 | Reserves +100 | 0 |
| Bank A | Reserves +100 | Deposit owed to fund +100 | 0 |
| Pension fund | Bonds −100, deposit +100 | No change | 0 |

**The invariant:** at the moment of purchase, QE is an **asset swap**. The central bank's balance sheet grows, and the private sector holds more money and fewer bonds. A purchase from a non-bank raises **both** reserves and broad money.

#### So why would a swap do anything?

A large buyer pushes bond prices **up**. A bond's **yield** is the return you get if you buy at today's price and collect the promised payments.

Take a bond that pays £102 in one year:

- At a price of £100, the yield is $102/100 - 1 = 2\%$.
- At a price of £101, the yield is $102/101 - 1 \approx 0.99\%$.

The payment is fixed, so a higher price means a lower yield. (QE usually targets longer-term bonds; one year just keeps the arithmetic clear.) The overnight rate may be stuck at its floor while longer-term rates still have room to fall.

```mermaid
flowchart TD
    A["QE purchases"] --> B["Bond prices rise, yields fall"]
    A --> C["Sellers hold more deposits"]
    C --> D["Some buy other assets, such as company bonds or shares"]
    B --> E["Cheaper longer-term borrowing"]
    D --> E
    D --> F["Higher asset prices"]
    A --> G["Signals resolve to meet the inflation target"]
    E --> H["Spending may rise"]
    F --> H
    G --> H
    H --> I["Output and inflation may rise"]
    A --> J["More reserves"]
    J -.->|"no automatic link"| K["More bank loans"]
```

These are the channels you already know (borrowing cost, asset price, expectations), reached through purchases rather than a rate cut. Each arrow can be weak. A household worried about losing its job may not borrow even when borrowing is cheap.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: does it matter who sells?

**Case:** The central bank buys £100 million of bonds, this time from **Bank A itself**.

| Step | Entry | Why |
| --- | --- | --- |
| 1 | Central bank: bonds +100, reserves +100 | It pays by crediting Bank A's account |
| 2 | Bank A: bonds −100, reserves +100 | One asset is swapped for another |
| 3 | Deposits: no change | No customer sold anything |
| 4 | Broad money: no change | Reserves are not part of broad money |

**Conclusion:** reserves rise in both cases. Broad money rises directly only when the ultimate seller is a non-bank.

#### Faded example: run it backwards

> [!question] Complete the QT entries  
> The central bank **sells** £40 million of bonds to an insurance company that banks at Bank B.
>
> 1. Insurer: bonds +40, deposit ____
> 2. Bank B: reserves ____, deposit owed ____
> 3. Central bank: bonds ____, reserves owed ____
> 4. Broad money changes by ____, and the insurer's net worth changes by ____.

> [!check]- Answer & Why
>
> 1. Deposit **−40**: the insurer pays for the bonds.
> 2. Reserves **−40**, deposit owed **−40**: Bank B settles with the central bank for its customer.
> 3. Bonds **−40**, reserves owed **−40**: the central bank's balance sheet shrinks.
> 4. Broad money **−40**, net worth **0**: this is a swap again, in the opposite direction.
>
> Extra supply of bonds to private holders tends to lower bond prices and raise yields, which tightens financial conditions.

QT does not require a sale. The central bank can let bonds **mature** (reach their repayment date) and not replace them. If the government rolls over that debt by selling a new bond to a private investor, the end result resembles the sale above.

#### Misconception 1: "QE means printing cash and handing it to households"

|  | QE | A cash gift to households |
| --- | --- | --- |
| Who receives money? | Sellers of assets | Households |
| What is given up? | A bond or other asset | Nothing |
| Immediate change in recipient's net worth | None at market price | Increase |
| Form of new money | Reserves, plus deposits if a non-bank sells | Cash or deposits |

QE can still make some households better off **indirectly**, for example by raising the value of assets they own. That benefit goes mostly to people who already own assets.

#### Misconception 2: "More reserves mean proportionally more loans"

The tempting story is that banks take deposits or reserves, lend them out, and the total multiplies by a fixed ratio.

The actual sequence differs. A bank creates a deposit **when it makes a loan**, then manages the reserves needed for payments. Lending to a household does not hand it reserves. QE adds reserves, but it does not by itself create a creditworthy borrower, and it does not directly give banks more capital. Banks can also earn the floor rate just by holding reserves, so a risky loan has to beat that.

**Evidence:** US bank reserves rose from under $100 billion in mid-2008 to nearly $3 trillion in 2014. Bank lending came nowhere near multiplying in step, and it fell for part of that period.

#### Spiral link: why was this not Zimbabwe?

Recall the quantity equation, $MV = PY$: money × velocity (how often money is spent) = price level × real output. Suppose $M = 1000$ and $V = 2$, so $PY = 2000$. If $M$ rises 15% to 1150 while $V$ falls to 1.76, then $PY = 2024$, a rise of only 1.2%. These numbers are illustrative. **More money need not mean proportionally higher prices when it is spent less often.**

| Zimbabwe and Venezuela | Typical QE |
| --- | --- |
| Money created to pay the government's bills | Existing assets bought from investors |
| Spent straight into an economy with collapsing production | Swapped into portfolios, often amid weak demand |
| Creation continued as prices spiralled | Guided by an inflation mandate and reversible |
| Expectations lost their anchor | Success depends on keeping them anchored |

This does **not** mean QE can never add to inflation. The high inflation of 2021–23 followed large QE, but also large government support to households and firms and severe supply shocks. Separating their contributions is difficult and still debated.

A government and a household also differ here. A household cannot create the money used to buy its own IOUs, while a central bank can create reserves to buy government bonds. That is extra room, not unlimited room: inflation and lost confidence remain real limits.

---

### QT in Practice

**Britain.** In September 2026 the Bank of England replaced its year-by-year QT decisions with a multi-year plan: £20 billion of sales a year, alongside maturing bonds, to finish unwinding its monetary-policy gilts by September 2034. Of the £488 billion then remaining, £120 billion is being kept to back banknotes, so the average pace is: [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-governor-to-the-chancellor---apf.pdf)

$$
\frac{488 - 120}{8 \text{ years}} = £46 \text{ billion per year}
$$

Auctions are paused while the Bank settles how to carry out the sales, with details due by April 2027. [bankofengland](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-governor-to-the-chancellor---apf.pdf)

**United States: QT has a floor too.** Banks need reserves to settle payments. The Federal Reserve ended its balance-sheet runoff on 1 December 2025, judging that reserves were nearing the "ample" level. Later that month it began buying short-term government debt to keep them ample. [federalreserve](https://www.federalreserve.gov/monetarypolicy/policy-normalization-qa.htm)[federalreserve](https://federalreserve.gov/newsevents/pressreleases/monetary20251210a.htm)

That second step looks like QE on a balance sheet, but its stated purpose was to keep the policy rate under control, not to push down longer-term borrowing costs. **Read the purpose and the assets bought, not only the size of the balance sheet.**

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> A commentator says: "Reserves have quadrupled, so loans and prices will soon quadrude too." In three or four sentences, explain what is wrong.

> [!check]- Answer & Why  
> Reserves are banks' balances at the central bank, and adding to them does not automatically create loans. Lending depends on capital, creditworthy demand and whether the loan is profitable compared with holding reserves. Prices depend on spending relative to what the economy can produce, and deposits created by QE may be spent slowly or used to buy other assets. Inflation can still rise, but no fixed ratio forces it to.
>
> A strong answer separates **two broken links**: reserves → loans, and money → prices.

> [!question] 2. Apply it to a new decision  
> A central bank's policy rate is at its effective lower bound. Inflation is 0.5% against a 2% target. It announces 300 billion of government bond purchases: 240 billion ultimately from insurers and 60 billion from banks' own holdings.
>
> a. What are the immediate changes in reserves and broad money?  
> b. Give one causal chain to higher inflation.  
> c. Give one reason that chain might fail.

> [!check]- Answer & Why  
> **a.** Reserves rise by **300 billion**, because every purchase is paid for with reserves. Broad money rises by **240 billion**, because only the non-bank sales create new deposits.
>
> **b.** One valid chain: purchases raise bond prices → yields fall → longer-term borrowing gets cheaper → firms and households spend more → the output gap narrows → inflation rises toward target.
>
> **c.** Firms may see too few customers to justify investing even at lower rates, or households may repay debt instead of spending. Repaying bank loans also destroys money, offsetting part of the increase.
>
> The 240 and 300 figures describe the **immediate** entries only. Later behaviour can change broad money further.

---

### Retention Anchors

**Core primitives**

- **Effective lower bound:** the practical floor for the policy rate, near but not necessarily at zero.
- **QE:** buy assets with new reserves.
- **QT:** sell assets, or let them mature without replacement, and reserves shrink.

**Causal edges**

- Purchase from a non-bank → reserves ↑ and deposits ↑.
- Purchase from a bank → reserves ↑, with no direct change in deposits.
- QE → bond prices ↑ → yields ↓ → spending **may** rise.
- QT → pressure in the opposite direction, with effects that need not be equal in size.

**Boundary conditions**

- Reserves do not mechanically multiply into loans.
- An asset swap is not a cash gift.
- Weak inflation after one round of QE does not prove it is harmless in every setting.
- Balance-sheet growth is not always QE: check the purpose.

**Next:** Reading a Central-Bank Decision Unaided, where you combine the rate decision, any balance-sheet change and the transmission channels.

Sources:

- [Bank of England: Governor's letter on the Asset Purchase Facility, 17 September 2026](https://www.bankofengland.co.uk/-/media/boe/files/letter/2026/letter-from-governor-to-the-chancellor---apf.pdf)
- [Federal Reserve: Questions and Answers on balance-sheet normalization](https://www.federalreserve.gov/monetarypolicy/policy-normalization-qa.htm)
- [Federal Reserve: FOMC statement, 10 December 2025](https://federalreserve.gov/newsevents/pressreleases/monetary20251210a.htm)

## Reading a Central-Bank Decision Unaided

## Reading a Central-Bank Decision Unaided

### Advance Organizer

**Goal.** Given a rate hike, cut or hold that you have never seen, you will write a five-line reading of it: shock, stance, channels, trade-off, and the news that would change the call.

**Two refreshers.**

- The real policy rate is the nominal rate minus expected inflation. You compare it with the neutral rate, which neither speeds up nor slows down the economy, and remember that effects arrive with long lags.
- When the policy rate can go little or no lower, a central bank can buy assets (quantitative easing), and it can later shrink those holdings (quantitative tightening).

**When to use this.** Use it for any scheduled policy decision, or for an inflation shock where you must say what a central bank might do.

> [!question] Entry Prediction  
> The US Federal Reserve kept its policy rate at 0% to 0.25% through all of 2021. A household survey's expected inflation for the year ahead rose from 3.0% in January to 4.8% in December. Did the policy stance stay the same, tighten or loosen? By about how much? [Substack](https://macrosight.substack.com/p/the-great-unanchoring-of-2022)

> [!check]- Answer & Why  
> **It loosened by about 1.8 percentage points.** Using the midpoint rate of 0.125%, the real rate went from $0.125 - 3.0 \approx -2.9\%$ to $0.125 - 4.8 \approx -4.7\%$. Borrowing became cheaper after inflation although no rate was changed. **Holding the nominal rate is not holding the stance.**

### Conceptual Why + Worked Example

#### Three ideas you need first

**Looking through temporary shocks** means deliberately not reacting to a rise in inflation that is expected to fade by itself. The reason is lags: a hike today mostly bites later, when the shock may be gone, so it would weaken jobs for little gain. This is defensible only if the shock is short-lived, expectations stay anchored, and it is not spreading into wages and other prices. The 1973 and 1979 oil shocks show the danger when a supply shock does spread.

**Balance of risks** is the comparison of two possible mistakes: inflation staying too high, and output and jobs ending up too weak. Ask both how likely and how costly each one is.

**Forward guidance** is what a central bank says about the likely future path of its policy. It matters because a two-year loan is priced on expected rates over two years, not only on today's rate. Words can therefore move borrowing costs before the policy rate moves.

#### The five-line read, and why each line is there

| Line | Question to answer | Why it comes here |
| --- | --- | --- |
| 1. Shock | Demand or supply? Fading or spreading? | The same inflation number can call for different responses |
| 2. Stance | Real rate versus neutral: where is it, and which way did it move? | The headline move can mislead |
| 3. Channels | How does this reach spending, and when? | A decision matters only through what it changes |
| 4. Trade-off | What is given up, and which risk is larger? | Justifies hike, cut or hold |
| 5. Flip data | What news would change the call? | Forecasts can be wrong |

For line 1, a demand shock usually pushes inflation and output the **same** way. An adverse supply shock pushes inflation up and output **down**.

```mermaid
flowchart TD
    A["Decision and statement"] --> B["Borrowing costs"]
    A --> C["Asset prices"]
    A --> D["Bank credit"]
    A --> E["Expectations, including forward guidance"]
    B --> F["Aggregate demand"]
    C --> F
    D --> F
    F -->|"with lags"| G["Output, jobs and inflation"]
    E --> B
    E -->|"price and wage setting"| G
    G -->|"new data"| A
```

In the bank-credit channel, remember that banks do not simply hand out a fixed pile of deposits. A new loan **creates** a deposit. Policy affects how many borrowers want loans and can afford them, and how willing capital-constrained banks are to lend.

#### Worked example: Bank of England, August 2022

**The facts at the time.** The Bank raised its policy rate by 0.5 percentage points to 1.75%, by eight votes to one. Its inflation target was 2%. Inflation was 9.4% in June and forecast to pass 13% late in the year, with a recession also forecast from that quarter. [mondovisione](https://mondovisione.com/media-and-resources/news/bank-of-england-bank-rate-increased-to-175-august-2022-monetary-policy-su-202284/)

**Line 1: Shock.** Mainly supply: wholesale gas prices had nearly doubled since May as Russia restricted supply. [mondovisione](https://mondovisione.com/media-and-resources/news/bank-of-england-bank-rate-increased-to-175-august-2022-monetary-policy-su-202284/)

*Why not look through it?* There were signs of spreading. Unemployment was low at 3.8%, job openings were very high, and firms expected to raise prices markedly. That creates a risk of second-round effects and a wage–price spiral. [mondovisione](https://mondovisione.com/media-and-resources/news/bank-of-england-bank-rate-increased-to-175-august-2022-monetary-policy-su-202284/)

**Line 2: Stance.** Households' expected inflation rose from 4.6% in May to 4.9% in August. [zawya](https://www.zawya.com/en/world/uk-and-europe/uk-public-inflation-expectations-at-record-high-for-coming-year-boe-survey-soz5uph0)

$$
\text{before: } 1.25 - 4.6 = -3.35\% \qquad \text{after: } 1.75 - 4.9 = -3.15\%
$$

*Why it matters:* a 0.5-point hike delivered only about 0.2 points of measured real tightening. (The August survey was taken just after the decision.) The real rate was still well below any neutral rate near zero or above, so policy was **still stimulating**, only slightly less.

*Robustness check:* households' expectation for the *following* year was 3.2%. Then $1.75 - 3.2 = -1.45\%$, which is still negative. [euronews](https://www.euronews.com/2022/09/16/britain-boe-inflation)

**Line 3: Channels.**

- **Borrowing cost and credit:** new fixed mortgage rates had already risen materially, and lenders reported less mortgage credit available. [mondovisione](https://mondovisione.com/media-and-resources/news/bank-of-england-bank-rate-increased-to-175-august-2022-monetary-policy-su-202284/)
- **Expectations:** the hike signalled commitment to the target. The guidance said there was no preset path, but the Bank would act forcefully if inflation looked more persistent. This is *conditional* guidance. [mondovisione](https://mondovisione.com/media-and-resources/news/bank-of-england-bank-rate-increased-to-175-august-2022-monetary-policy-su-202284/)
- **Balance sheet:** the Bank also signalled that it was provisionally minded to start selling government bonds after September, which is quantitative tightening. [mondovisione](https://mondovisione.com/media-and-resources/news/bank-of-england-bank-rate-increased-to-175-august-2022-monetary-policy-su-202284/)
- **Asset prices:** other things equal, higher expected rates lower asset values and so restrain spending.

**Line 4: Trade-off and balance of risks.** Hiking could deepen a recession. Waiting could let high inflation become built into wages and expectations. The majority judged persistence the larger risk. It also could not undo the loss of real income caused by costlier gas.

*No single obvious answer:* one member wanted only 0.25 points, arguing that squeezed incomes and earlier hikes would already slow demand. Same data, different weighing of risks. [mondovisione](https://mondovisione.com/media-and-resources/news/bank-of-england-bank-rate-increased-to-175-august-2022-monetary-policy-su-202284/)

**Line 5: Flip data.** A smaller or slower path would be supported by falling gas prices, cooling wage growth or a sharp rise in unemployment. A more forceful path would be supported by rising services inflation or longer-term expectations.

*Government budgets matter too.* Support for household energy bills can lower measured prices or protect spending power. Protecting spending adds demand, which the central bank must include in lines 1 and 4.

### Faded Example

**US Federal Reserve, September 2024.** The Fed cut its policy rate range by half a point, to 4.75%–5%, from 5.25%–5.50%. [federalreserve](https://federalreserve.gov/mediacenter/files/FOMCpresconf20240918.pdf)

| Fact | Value |
| --- | --- |
| Unemployment | 4.2%, up from earlier lows |
| Inflation on the Fed's preferred consumer price measure | 2.2% over 12 months, 2.7% excluding food and energy |
| Fed officials' median inflation forecast for next year | 2.1% |
| Officials' median long-run neutral rate (nominal) | 2.9%, with a 2% target [federalreserve](https://federalreserve.gov/mediacenter/files/FOMCpresconf20240918.pdf) |

**Line 1: Shock (done for you).** The earlier inflation surge had largely faded, and the labour market was cooling. The main new concern was weakening demand for workers.

**Line 3: Channels (partly done).** Cheaper borrowing and higher asset values support spending, with lags. Guidance: no preset course; decisions meeting by meeting. [federalreserve](https://federalreserve.gov/mediacenter/files/FOMCpresconf20240918.pdf)

> [!question] Fill in lines 2, 4 and 5
>
> - **Line 2:** Compute the real rate before and after, using midpoints and 2.1% expected inflation. Compare each with real neutral. Is policy now stimulating?
> - **Line 4:** State both risks.
> - **Line 5:** Name one piece of news that would slow the cuts and one that would speed them.

> [!check]- Answer & Why  
> **Line 2.** Real neutral is $2.9 - 2.0 = 0.9\%$. Before: $5.375 - 2.1 \approx 3.3\%$. After: $4.875 - 2.1 \approx 2.8\%$. Policy became **less restrictive but remained restrictive**. A cut is not automatically stimulus. The neutral rate is uncertain, but the gap here is large.
>
> **Line 4.** Cutting too quickly could stall the fall in inflation. Cutting too slowly could weaken jobs unnecessarily. The Fed judged the two risks roughly in balance. With the real rate far above estimated neutral, balanced risks argued for moving toward neutral.  
> [federalreserve](https://federalreserve.gov/mediacenter/files/FOMCpresconf20240918.pdf)  
> **Line 5.** *Slower:* inflation stays high or rises while the economy stays solid. *Faster:* unemployment rises unexpectedly or inflation falls more quickly than forecast.

### Boundary Conditions & Failure Modes

| When the read gets shaky | What to do |
| --- | --- |
| The neutral rate cannot be observed | Use a range. If the real rate falls inside it, say the stance is unclear |
| Different measures of expected inflation disagree | Compute both. If the verdict flips, report that |
| Banks cut lending sharply (a credit crunch) | Conditions can tighten without any rate change, so do not rely on line 2 alone |
| The policy rate is at its effective lower bound | Examine guidance and quantitative easing |
| Supply and demand shocks arrive together | Say which part each explains, and admit uncertainty |
| A solvent bank faces a run | Treat this as a lender-of-last-resort action, which need not signal a new stance |
| Forward guidance is not believed, or events change | Treat guidance as a conditional forecast, not a guarantee |

One more trap is **hindsight**. Judge a decision first by what could be known that day. Because of lags, next month's inflation figure says very little about whether it worked.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> The invented country of Arden has a central bank that **holds** its policy rate at 7%. A year ago, expected inflation was 6%. It is now 3%, equal to the target. Real neutral is estimated at 1% to 2%. Unemployment has risen from 4% to 6%, and new lending is falling. The bank says rates will "stay at this level for an extended period."
>
> Write all five lines and give your call.

> [!check]- Answer & Why
>
> 1. **Shock:** Demand appears weak: unemployment is up, lending is down and inflation expectations have fallen. Earlier tight policy may be part of the cause, so check for other explanations.
> 2. **Stance:** The real rate rose from $7 - 6 = 1\%$ to $7 - 3 = 4\%$. It went from the bottom of the neutral range to well above it. **The hold tightened policy sharply.**
> 3. **Channels:** Costly borrowing, pressure on asset prices and weaker credit all restrain demand. The guidance keeps expected future rates high, adding restraint now. More effects are still to come because of lags.
> 4. **Trade-off:** Holding guards against inflation returning, but risks a deeper downturn. On these facts, the balance of risks has tilted toward weakness. A defensible call is a gradual cut, or at least guidance that opens the door to one.
> 5. **Flip data:** Rising expected inflation or fast wage growth would support holding. A further jump in unemployment would support faster cuts.

> [!question] Transfer: a tariff dispute  
> A country imposes a 10% tariff (a tax on imports). Imports make up 15% of the consumer basket. Assume the tax is passed fully into their prices. Trading partners retaliate with tariffs on this country's goods. Inflation was at its 2% target, and long-term expectations are steady at 2%.
>
> Should the central bank hike? Estimate the direct price effect and read the case.

> [!check]- Answer & Why  
> **Direct effect:** $0.15 \times 10\% = 1.5\%$ added to the price level. If nothing else happens, inflation is about 1.5 percentage points higher for a year and then drops back.
>
> **Shock:** The tariff works like an adverse supply shock. Retaliation also cuts demand for the country's exports, so output faces extra downward pressure.
>
> **Stance and channels:** A hold lowers the real rate if you use the temporary one-year expectation, but much less, or not at all, on a longer-term measure. A hike would restrain demand mostly after the one-off price effect had passed.
>
> **Call:** A hold that looks through the price jump is reasonable, with guidance stating that the bank will act if the jump spreads. It is not the only defensible call. If inflation had already been high for years, or expectations were fragile, the case for hiking would be much stronger.
>
> **Flip data:** Faster wage growth, broad price rises in goods and services that are not imported, or rising long-term expectations would point to a hike. A sharp fall in output and jobs could point to a cut.

### Retention Anchors

**Decision triggers**

- "Rates unchanged": recompute the real rate.
- "Rates cut": check whether it is still above neutral.
- "Inflation up": check whether output is moving the same way or the opposite way.
- "Temporary": test for spreading to wages, other prices and expectations.

**Invariants**

- Real rate $\approx$ nominal rate $-$ expected inflation.
- **Level** tells you whether policy is restrictive or stimulating. **Change** tells you whether it tightened or loosened.
- Every call gives something up and depends on data that can change.

**Error traps**

- Reading the direction of the nominal move as the stance.
- Treating a majority vote or your own preference as the one correct answer.
- Treating forward guidance as a promise.
- Judging a lagged policy by immediate results.

**The five words to write down:** Shock, Stance, Channels, Trade-off, Flip.

## Chapter 4 Synthesis: Central-Bank Decisions and Transmission

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    M["Mandate: goals set by law"] --> D["Decision: Shock, Stance, Channels, Trade-off, Flip"]
    S["Demand or supply shock"] --> PI["Inflation"]
    S --> Y["Output and jobs"]
    PI --> D
    Y --> D

    D --> W["Window rates move the corridor"]
    D --> O["Open market operations change reserves"]
    W --> ON["Overnight interbank rate"]
    O --> ON

    ON --> RR["Real rate compared with neutral"]
    E["Expected inflation"] --> RR
    D --> E

    RR --> B["Borrowing-cost channel"]
    RR --> A["Asset-price channel"]
    RR --> C["Bank-credit channel"]

    D --> Q["QE or QT"]
    Q --> A

    B --> AD["Demand"]
    A --> AD
    C --> AD
    E --> AD

    AD -->|"with long lags"| Y
    Y --> PI
    E --> WP["Wage and price setting"]
    WP --> PI
    PI --> E
```

**The chapter in one line:** a decision moves financial conditions, conditions move demand after a delay, and expectations affect both how tight policy is and how costly disinflation becomes.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Nominal rate vs real rate** | Stating what was announced or what a contract charges | Judging pressure on demand | Calling an unchanged nominal rate "unchanged policy" |
| **Stance (level) vs move (change)** | Comparing the real rate with neutral | Comparing policy now with before | Assuming every cut is stimulative |
| **Window rates vs open market operations** | Moving the corridor's bounds | Changing reserve quantity and pressure within the corridor | Expecting reserve changes to matter equally in every setup |
| **Policy rate change vs QE/QT** | Changing the overnight rate | Changing the central bank's asset holdings, with QE used mainly near the lower bound | Treating QE as a cash gift |
| **QE vs other balance-sheet growth** | Purchases aim to lower yields and support demand | Purchases serve another purpose, such as keeping reserves ample | Reading every balance-sheet rise as stimulus |
| **Disinflation vs deflation** | Inflation is falling but stays positive | The general price level is falling | Expecting prices to return to old levels |
| **Demand shock vs supply shock** | Inflation and output usually move the same way | They usually move in opposite ways | Assuming one rate move can fix both problems |
| **Asset-price vs bank-credit channel** | Borrowers' or owners' wealth and collateral change | Banks' willingness to lend changes | Missing that falling asset prices can feed tighter lending |
| **Expectations channel vs promise** | Guidance changes what people believe and do now | A commitment truly binds future action | Treating forward guidance as guaranteed |

### Interleaved Practice Set

All numbers below are invented for practice.

> [!question] Problem 1: The meeting where "nothing happened"  
> A central bank holds its policy rate at 6.5%. Since the last meeting, expected inflation has fallen from 5% to 3%. The neutral real rate is estimated at 1% to 2.5%.
>
> Did the stance change? Name two ways demand could be affected, and say why next month's data cannot settle whether holding was right.

> [!check]- Answer & Why  
> **Stance:** using $r \approx i - \pi^e$, the real rate rose from about 1.5% to about 3.5%.
>
> - Before, 1.5% was inside the neutral range, so the verdict was uncertain.
> - After, 3.5% is above the whole range, so policy is restrictive.
> - Policy tightened although the announced rate did not move.
>
> **Channels:** borrowing is more expensive and saving more rewarding in purchasing-power terms. [Inference] Higher real rates can also lower asset prices, weakening collateral and lending.
>
> **Timing:** effects on spending, jobs and prices arrive with a lag, so next month's data mostly reflect earlier conditions.

> [!question] Problem 2: A cut that still restrains  
> The deposit floor is 4%, the lending ceiling 6% and the overnight rate 5.2%. The central bank lowers both window rates by 1 percentage point. Expected inflation stays at 2% and neutral is about 1%.
>
> A commentator says: "The bank is now printing money to stimulate the economy." Evaluate this. Also, which fixed-payment bond would usually rise more in price if its yield fell by the same amount: a 2-year or a 10-year bond?

> [!check]- Answer & Why
>
> - **Overnight rate:** [Inference] if it keeps the same position in the corridor, it falls to about 4.2%. No change in banknotes is needed.
> - **Real rate:** it falls from about 3.2% to about 2.2%.
> - **Verdict:** policy **loosened** but remains **restrictive**, because 2.2% is above neutral. The commentator confuses the move with the stance.
> - **Bonds:** the 10-year bond usually rises more, because its payments are further away.
>
> In real markets, a cut that was already expected may move bond prices little on the day.

> [!question] Problem 3: Energy prices jump  
> Energy costs surge. Inflation rises from 3% to 7% and output weakens. The policy rate is 4%, expected inflation has risen from 3% to 5%, and neutral is 1%. An official says, "The shock is temporary, so holding is the neutral choice."
>
> Test the claim and give the trade-off.

> [!check]- Answer & Why  
> **Shock:** mainly supply, because inflation rose while output weakened.
>
> **Stance:** the real rate fell from about 1% to about $-1\%$. Holding now **stimulates** demand, so it is not neutral.
>
> **Test of "temporary":** check whether price rises are spreading to wages, other prices and expectations. Expectations have already risen.
>
> **Trade-off:** a policy rate near 6% would restore a roughly neutral real rate, and a higher one would restrain demand. [Inference] Raising it limits persistent inflation at the cost of more lost output and jobs. Volcker's disinflation shows that this cost can be large, but not what it will be here.
>
> **Flip:** holding becomes easier to defend if expected inflation returns to about 3% and wage growth stays contained.
>
> The size and speed of any increase remain a judgment call.

> [!question] Problem 4: At the floor  
> The policy rate is at its effective lower bound of 0.25% and demand is weak. The central bank buys 100 billion pesos of government bonds: 60 billion from pension funds and 40 billion from banks for the banks' own holdings.
>
> What happens directly to reserves and deposits? Will lending rise by a fixed multiple? What if expected inflation then falls from 0.5% to $-1\%$?

> [!check]- Answer & Why
>
> - **Reserves:** up 100 billion.
> - **Deposits:** up 60 billion directly, from the non-bank sales only.
> - **Lending:** there is no fixed multiple. It depends on borrowers' demand and banks' willingness to lend. The sellers swapped bonds for money-like assets, so this was not a gift.
> - **Intended channel:** bond prices up, yields down, and spending **may** rise.
> - **Real rate:** it rises from about $-0.25\%$ to about $1.25\%$. Falling expectations tighten policy, working against QE, and the policy rate has little or no room to offset this.

### Novel Transfer Challenge

> [!question] The island with two policies at once  
> The fictional Republic of Talim has 22% inflation and 20% expected inflation. Its neutral real rate is estimated at 2% to 4%.
>
> The central bank raises its announced policy rate from 18% to 24%, with a corridor of 22% to 26%. The same week, it starts large government bond purchases to help fund the budget. The extra reserves push the overnight rate to 22%.
>
> Few households borrow from banks, and most existing mortgages have fixed rates.
>
> Assess the package using Shock, Stance, Channels, Trade-off and Flip.

> [!check]- Answer & Why  
> **Shock:** the source of inflation is not given. Output, spending, wage and cost data are needed to separate demand from supply.
>
> **Stance:** rates are high, so use the division formula:
>
> $$
> r = \frac{1+i}{1+\pi^e} - 1
> $$
>
| Rate used | Real rate | Against neutral of 2% to 4% |
| --- | --- | --- |
| Old 18% | about $-1.7\%$ | Stimulative |
| Announced 24% | about $3.3\%$ | Unclear, inside the range |
| Actual overnight 22% | about $1.7\%$ | Mildly stimulative, just below the range |
>
> Policy tightened compared with 18%, but much less than announced. The overnight rate that markets face matters more here than the headline.
>
> **Why the purchases conflict:** they add reserves and pull the overnight rate toward the floor. Their purpose is budget funding, not QE to support demand at a lower bound, but they can still loosen conditions.
>
> **Channels:** [Inference] the borrowing-cost effect on households is likely weak or slow, because few borrow and many mortgages are fixed. Saving, asset prices, business credit and expectations can still transmit. Expectations are at risk if people conclude that budget needs come before inflation control.
>
> **Trade-off:** bringing the overnight rate clearly above neutral would restrain inflation more, but raises the likely output cost and the government's borrowing cost. [Inference] Credible, consistent action could reduce that cost if expectations fall faster.
>
> **Flip:** if expected inflation fell to 14% with the overnight rate still 22%, the real rate would be about 7%. The case would then shift from tightening further toward considering cuts.
>
> **Defensible call:** stop or offset the purchases' effect on reserves and keep the overnight rate at or above 24%. With expectations at 20%, exceeding the top of the neutral range takes a rate above about 24.8%. How far above depends on the data and on the output loss the mandate allows policymakers to accept.


# The Balance of Payments

## Two Long Deficits: Australia and Pre-2010 Greece

## Two Long Deficits: Australia and Pre-2010 Greece

### Advance Organizer

**Where this fits:** this unit opens up the Balance of Payments, the record of how a country deals with the rest of the world. The next unit turns what you learn here into a formal ledger.

**The problem it solves:** a headline says, "Our country has a huge trade deficit." Should you worry? Two real episodes show why the headline alone can't answer that.

- **Australia** bought more from abroad than it sold for most of roughly four decades, up to the late 2010s.
- **Greece** also did so in the 2000s. In 2010 it could no longer borrow on terms it could afford, and needed emergency loans from euro-area governments and the International Monetary Fund (IMF), an institution that lends to countries in trouble.

**Two refreshers**

- *Balance sheets (ch00.it06):* every financial claim is one party's asset (something it holds) and another's liability (something it owes).
- *Spending is income (ch02.it02):* what a buyer spends on something, its seller receives.

**Words for this unit**

- **Exports:** goods and services sold to foreigners.
- **Imports:** goods and services bought from foreigners.
- **Trade balance:** exports minus imports. Below zero is a **deficit**, above zero is a **surplus**.

> [!question] Entry Prediction  
> Country A and Country B each export 100 and import 120 every year. Which is in more danger? Choose A, B, "equal" or "can't tell", and write down what else you would want to know.

> [!check]- Answer & Why  
> **Can't tell.** The two numbers show the size of the gap. They don't show how it was paid for, what the extra goods were used for, or what must be paid back later. Those three facts carry most of the risk.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: where does the extra 20 come from?

A country sells 100 of wool and ore abroad and buys 120 of cranes, cars and medicine. Foreign sellers want the full 120.

**Worked Example 1**

| Step | Action | Why |
| --- | --- | --- |
| 1 | $100 - 120 = -20$ | The trade balance is a deficit of 20. |
| 2 | Exports pay for 100 of the imports. | Money earned from foreigners can be spent on foreign goods. |
| 3 | Borrow 15 from a foreign bank. | The country gives an **IOU**, a promise to repay with interest. |
| 4 | Sell foreigners a share in a local port company worth 5. | The country gives up **ownership**, including future profits from that share. |
| 5 | $100 + 15 + 5 = 120$ | The imports are fully paid for. |

So the country did not get 20 of extra goods for free. It handed over **claims**: a debt and a piece of an asset.

#### Representational: two sides of the same trade

```mermaid
flowchart LR
    W["Rest of the world"] -->|"Goods and services worth 120"| H["Home country"]
    H -->|"Goods and services worth 100"| W
    H -->|"IOU worth 15"| W
    H -->|"Port company share worth 5"| W
```

#### Abstract: the rule

$$
\text{Trade balance} = X - M
$$

Here $X$ is exports and $M$ is imports. When goods and services are the only things paid for across the border:

$$
M - X = \text{new borrowing from foreigners} + \text{assets sold to foreigners}
$$

"Assets sold" includes spending down things already owned abroad, such as money held in a foreign bank.

The two ways of **financing** (paying for) a deficit behave differently:

|  | Borrowing | Selling ownership |
| --- | --- | --- |
| What foreigners get | Interest and repayment | A share of profits |
| If the project fails | The debt is still owed | The foreign owner shares the loss |
| If the project succeeds | Lender gets only what was promised | Foreign owner shares the gain |

#### The deciding question: what did the funds become?

"**Use of foreign funds**" means what the borrowed or raised money was spent on. Picture two economies with the same deficit and the same size of loan.

<!-- tapestry-visual:start id=ch05.it01.v1 -->
![Side-by-side comparison. Both economies receive the same loan. One builds a port whose exports help repay it. The other uses up the goods and still owes the debt.](Attachments/ch05_it01_v1.jpg)
*Same loan, different leftovers: only the left economy has built a new way to repay.*
<!-- tapestry-visual:end id=ch05.it01.v1 -->

**Worked Example 2.** Both borrow 20 at 5% interest, so the first year's interest is $20 \times 0.05 = 1$.

- **Port economy:** the port improves the trade balance by 3 a year, after running costs. It pays 1 of interest and repays 2 of the loan. *Why it works:* the new earnings exceed the interest. If they start at once and last, the loan is cleared during the ninth year.
- **Consumption economy:** nothing new is earned. Suppose it borrows each year's interest too. After ten years it owes $20 \times 1.05^{10} \approx 32.6$. *Why:* interest is charged on earlier interest (compound growth).

> [!question] Faded Example: your turn  
> A country borrows 40 at 5% to build a stadium. It improves the trade balance by 1.5 a year. Find (a) the first year's interest, (b) the debt after one year if all 1.5 goes to the lender and the rest is borrowed, and (c) your verdict.

> [!check]- Answer & Why  
> (a) $40 \times 0.05 = 2$.  
> (b) $40 + 2 - 1.5 = 40.5$.  
> (c) The debt **grows**. Building something lasting is not enough. It has to produce enough to cover what the funding costs. This counts money returns only, and a stadium may have other value to residents.

### First-Principles Mechanism & Misconceptions

#### Why a claim must leave

Foreign sellers give up goods in exchange for something: other goods now, or a claim on the future. A deficit and its financing are therefore two sides of the same dealings. Lenders' willingness to lend also helps make the large purchases possible.

**Where the simple rule stops:** money also crosses borders as interest, profit payments and gifts. These change how much a country must borrow or sell. Australia is a clear case. Its trade deficit averaged about 1½% of GDP from 1980 to the mid-2000s. Its wider gap, which includes interest and profits paid to foreigners, was around 4½% of GDP. The next unit records these items separately. [rba](https://www.rba.gov.au/publications/rdp/2007/2007-02/optimality-sustainability-empiracal.html)[rba](https://www.rba.gov.au/publications/rdp/2007/2007-02/conclusion.html)

#### Australia: what came in

During the 2000s mining boom, Australia imported much expensive equipment, including machinery for processing liquefied natural gas. A large share of mining investment was funded by foreign companies taking ownership, not only by loans. Later, the added production capacity, helped by high prices for what Australia sells, raised export earnings. [Statement on Monetary Policy – November 2011 Box B: The Mining Sector and the External Accounts +2](https://www.rba.gov.au/publications/smp/2011/nov/box-b.html)

The story is not purely one of investment. Research at Australia's central bank also found signs that Australians preferred to consume sooner than people elsewhere. [rba](https://www.rba.gov.au/publications/rdp/2007/2007-02/optimality-sustainability-empiracal.html)

#### Greece: what came in

Greece's trade deficit was about 11.5% of GDP in 2008, far larger than Australia's average. Consumption was high: households' share was 73% of GDP, against 57% across the euro area, in figures from around the crisis. The IMF describes the pre-crisis gaps as driven largely by the government sector. Some funds did go into building, including homes, but a home earns little from foreigners. [Greece Trade Summary +2](https://wits.worldbank.org/CountryProfile/en/Country/GRC/Year/2008/Summary)

|  | Australia | Pre-2010 Greece |
| --- | --- | --- |
| Size of trade gap | Usually modest | Very large by 2008 |
| Prominent use of funds | Business investment, notably mining | Consumption and government spending |
| Form of funding | Loans and ownership | Heavy government borrowing |

**[Inference]** Use of funds helps explain the different outcomes, but it is not the only cause. Size, form of funding and other conditions covered later also differed. These are not two identical countries with one changed feature.

A country is also not one giant household. Its "borrowing" is the total of many households, firms and a government, each with separate promises.

#### Misconception 1: "A trade deficit is a loss"

> [!question] Predict  
> A firm that spends 120 and earns 100 has lost 20. A country imports 120 and exports 100, using the extra 20 to buy cranes and paying with a 20 loan. How much has its net worth (assets minus liabilities) changed at the moment of purchase?

> [!check]- Answer & Why  
> **Refute:** zero. It gained cranes worth 20 and a debt of 20: $20 - 20 = 0$.  
> **Repair:** importing is an exchange. If the extra goods were instead consumed, net worth would fall by 20, because the debt remains and no asset does. Judge what is left behind and what it can earn. A firm that borrows to buy a machine hasn't made a loss by doing so either.

#### Misconception 2: "A better trade balance means a stronger economy"

> [!question] Predict  
> A country's trade deficit shrinks sharply. Must its economy be doing better?

> [!check]- Answer & Why  
> **Refute:** no. Greece's deficit shrank by 10% of GDP between 2007 and 2012, during a severe slump. The improvement came from lower imports, while exports fell.  
> **Repair:** ask *why* the balance moved. Selling more is different from being unable to afford purchases. A surplus country is also collecting claims on foreigners, and those borrowers can default. [pure.royalholloway.ac.uk](https://pure.royalholloway.ac.uk/files/26649214/arkolakis_doxiadis_galenianos_greek_trade_adjustment_september_2014.pdf)

### Contrasting Cases

| Case | What happens | Judgment |
| --- | --- | --- |
| **1. New mine** | Deficit pays for equipment. Foreigners buy part of the mine. | Can raise future earnings. Profits are shared with the foreign owners. |
| **2. Spending spree** | Deficit pays for everyday consumption. The government borrows abroad, year after year. | Riskier: debt accumulates with no matching new earning power. |
| **3. Drought year** | Deficit pays for imported food, using a one-time loan. | Consumption, yet possibly sensible if the drought passes and income can repay. |
| **Non-example** | Exports equal imports. The government spends more than it taxes and borrows from its own citizens. | A **budget deficit**, but **not** a trade deficit. |

The lesson from case 3 is that "consumption" does not automatically mean "bad". Ask whether the need is temporary and how repayment will happen.

### Exit Check (Unassisted Production)

Write each answer before opening it.

> [!question] 1. Mechanism recall  
> In your own words: what does a country give when imports exceed exports, and why must it give anything?

> [!check]- Answer & Why  
> It gives foreigners claims: IOUs, ownership of assets, or assets it already held abroad. Sellers don't hand over the extra goods for free, so whatever exports don't pay for must be covered another way.

> [!question] 2. Discrimination  
> A country's trade deficit falls from 8% to 5% of GDP. A reporter says, "It is now paying down its foreign debt." Is that right?

> [!check]- Answer & Why  
> **Not on this evidence.** A smaller deficit is still a deficit. It is a flow that still needs new borrowing or asset sales. A smaller rate of adding is not a reduction in the stock. The debt could fall through other transactions, such as selling assets to repay it, but the trade figure does not show that.

> [!question] 3. Novel transfer  
> Veldora exports 200 and imports 230 in each of three years. Each year, a foreign company pays 20 for a share of a new copper mine, which buys imported equipment. The government also borrows 10 abroad to raise pensions.  
> (a) Show that the funding matches the gap, and total each source over three years.  
> (b) Which part is more worrying, and why?  
> (c) A minister proposes a large **tariff** (a tax on imports) to end the deficit. Name one cost this could have.

> [!check]- Answer & Why  
> (a) The gap is $230 - 200 = 30 = 20 + 10$. Over three years, there is 60 of ownership sold and 30 borrowed.  
> (b) The **pension borrowing** is more worrying. It builds no new export earnings and must be repaid even if times turn bad. The mine stake has no fixed repayment and the foreign owner shares the risk, though some future profits will go abroad.  
> (c) The tariff could make mine equipment more expensive, delaying or cancelling a project that might have raised export earnings. Pensions are a real need too, but the question is how to pay for them over time.

> [!question] 4. Spiral link: IOUs over time  
> A country owes 50, due now. A project it funded yields 3 a year toward interest. To roll over (replace old debt with new), lenders raise the rate from 4% to 9%. What changes?

> [!check]- Answer & Why  
> Yearly interest rises from $50 \times 0.04 = 2$ to $50 \times 0.09 = 4.5$. The project covered the old interest with 1 to spare. It now falls 1.5 short. The country must find the money elsewhere, borrow more, or risk default. A debt that looked manageable can stop being so when it has to be renewed.

### Retention Anchors

**Primitives**

- Trade balance = exports − imports.
- A deficit is financed by borrowing or by selling assets.
- Use of funds: what did the extra purchasing become?

**Causal edges**

- Imports exceed exports → claims go to foreigners.
- Funds raise future earnings by more than they cost → repayment gets easier.
- Funds are used up, or earn less than the interest → debt burden can grow.
- Renewal at a higher rate → a once-manageable debt can become unaffordable.

**Refuted**

- "Deficit means loss." An import is an exchange, so check what is left and what is owed.
- "A better balance means strength." A collapse in imports can improve it.

**Four questions for any deficit:** How big? Paid for how? Used for what? Repaid from what?

## The Balance-of-Payments Ledger

## The Balance-of-Payments Ledger

### Advance Organizer

In the last unit, Australia ran long deficits without a crisis, while pre-2010 Greece ran large ones and then lost its lenders. To compare cases like these, you need to know what was recorded, and what paid for it.

**Goal:** book any cross-border transaction into a ledger and show why the entries offset.

**You already have:** the idea from *Two Sides of Every Claim* that one party's financial asset is another party's liability.

**Use this procedure when** something of value passes between a **resident** and a **non-resident**. A resident is a person or business whose main economic base is in the country, whatever their passport.

The **balance of payments** is the record of all such transactions over a period, so it measures flows. It has two main accounts:

| Account | What it records | Everyday question |
| --- | --- | --- |
| **Current account** | Goods, services, income, and gifts | What did we sell, buy, earn, pay, or give? |
| **Financial account** | Changes in assets held abroad and in liabilities to foreigners | Who now owns or owes what? |

The current account has four parts:

- **Goods:** physical items, such as bananas or machines.
- **Services:** work sold across borders, such as call-center support.
- **Primary income:** pay for work or for the use of money, such as wages, interest, and **dividends** (profits paid to owners).
- **Secondary income:** transfers with nothing given in return, such as **remittances** (money sent home by people living abroad).

The first two together make the trade balance you already know.

> [!question] Entry Prediction  
> A foreign company pays 100 million pesos to buy a local factory. A news report says, "The country just earned 100 million from abroad, the same as exporting 100 million of bananas." What is wrong with this, if anything?

> [!check]- Answer & Why  
> The money did arrive, but it was not earned in the way export money is. The country gave up **ownership** of a factory, and future profits from it now belong to a foreigner. This goes in the financial account. A banana sale goes in the current account and leaves no one with a continuing claim on the country.

### Conceptual Why + Worked Example

#### Why the entries offset

Every transaction has two sides of equal value. Something is delivered, and something is given for it. **Double-entry balance of payments** means writing down both.

One sign rule covers every entry, from the home country's point of view:

- **Plus (credit):** residents **gave** something: goods, services, an asset, or an IOU.
- **Minus (debit):** residents **got** something: goods, services, an asset, or relief from a debt.

So an exporter who is paid books a **minus** for the money. That looks odd at first. The reason is that a bank deposit abroad is an asset, and the exporter has just acquired one.

#### The procedure

```mermaid
flowchart TD
    T["Resident deals with non-resident"] --> S["Split into two legs of equal value"]
    S --> Q{"What is each leg?"}
    Q -->|"Goods, services, income, gift"| CA["Current account"]
    Q -->|"Deposit, loan, bond, share, ownership"| FA["Financial account"]
    CA --> G["Resident gave: plus. Resident got: minus"]
    FA --> G
    G --> Z["The two legs sum to zero"]
```

#### Worked example: one year in an invented economy

All amounts are in millions of pesos. To keep things simple, every payment moves through residents' bank deposits abroad.

| # | Transaction | Current account | Financial account | Why |
| --- | --- | --- | --- | --- |
| 1 | Export bananas | +80 | −80 | Gave goods, got a deposit |
| 2 | Import machinery | −150 | +150 | Got goods, gave up a deposit |
| 3 | Sell call-center services | +30 | −30 | Gave a service, got a deposit |
| 4 | A nurse who has lived abroad for years sends money to family | +40 | −40 | Got a deposit and gave nothing, so the transfer line is the matching entry |
| 5 | Foreigner buys a local factory | none | +100 and −100 | Gave ownership, got a deposit |
| 6 | Pay interest to foreign lenders | −10 | +10 | Got the use of their money, gave up a deposit |

#### Add each column

$$
\text{Current account} = 80 - 150 + 30 + 40 - 10 = -10
$$

$$
\text{Financial account} = -80 + 150 - 30 - 40 + 100 - 100 + 10 = +10
$$

$$
\text{Current account} + \text{Financial account} = 0
$$

(This unit sets aside a small third account and measurement errors. Both appear under Boundary Conditions.)

#### Read the result

**The trade balance is not the current account.** Trade is $80 + 30 - 150 = -40$. Remittances add 40 and interest subtracts 10, leaving only $-10$. The Philippines shows a similar pattern: money from Filipinos living abroad offsets a large part of a wide goods trade gap.

**The factory sale did not shrink the current account deficit.** Both of its legs are in the financial account. Counting it as export earnings would turn a deficit of 10 into a false surplus of 90.

**What covered the deficit?** Foreigners' ownership in the country rose by 100. Residents' deposits abroad rose by 90. Foreigners' claims therefore grew by 10 more than residents' claims did, which matches the deficit.

**A trade deficit is not money thrown away.** The country received machinery for its payment. Whether that is wise depends on what the machinery earns and how the gap is financed.

### Faded Example

Same rules, new year, amounts in millions of pesos. Fill in each **?**.

> [!question] Complete the ledger
>
| # | Transaction | Current account | Financial account |
| --- | --- | --- | --- |
| A | Export garments, 60 | +60 | −60 |
| B | Import oil, 90 | ? | ? |
| C | Government sells 50 of **bonds** (tradable IOUs) to foreigners | none | +50 and ? |
| D | Pay dividends of 5 to foreign owners | ? | ? |
| E | Workers living abroad send home 25 | ? | ? |
>
> Then find the trade balance, the current account, and the financial account.

> [!check]- Answer & Why
>
| # | Current account | Financial account | Why |
| --- | --- | --- | --- |
| B | −90 | +90 | Got oil, gave up a deposit |
| C | none | +50 and **−50** | Gave an IOU, got a deposit |
| D | −5 | +5 | Paid for the use of foreign owners' funds |
| E | +25 | −25 | Transfer entry matches the deposit received |
>
> Trade balance: $60 - 90 = -30$.
>
> Current account: $60 - 90 - 5 + 25 = -10$.
>
> Financial account: $-60 + 90 + 50 - 50 + 5 - 25 = +10$.
>
> They sum to zero. The bond sale raised cash but did not improve the current account, because borrowing is not earning.

### Boundary Conditions & Failure Modes

#### "It balances" does not mean "it is safe"

The ledger records what **did** happen. It does not promise that lenders will keep lending on the same terms.

Greece's current account deficit was roughly 15% of GDP in 2008. In 2010, private lenders would no longer finance the government on affordable terms. Emergency loans came from European governments and the International Monetary Fund (IMF), an institution that lends to countries in payment trouble. The deficit still had to shrink sharply. Much of that happened through lower spending and imports, during a deep recession with unemployment above 25%.

The ledger balanced before, during, and after. The crisis was in **how** it was made to balance.

#### Where the simple procedure needs care

| Situation | What happens |
| --- | --- |
| Food is donated from abroad | Goods got (−) and a transfer (+). Both legs are in the current account, so "one leg in each account" is not a rule. |
| A local bank lends to a local business | No entry, because both parties are residents. |
| A local bank lends to a foreign business | The bank gains a loan (−) and owes a new deposit (+). The lending creates the deposit, so no earlier saver's money had to be handed over. |
| Published totals do not sum to zero | Data come from different sources and miss things. The gap is reported as **net errors and omissions**. |
| Debt forgiveness and some one-off transfers | These go in a small **capital account**, which this unit otherwise sets to zero. |

#### Check the sign convention of any published table

IMF-standard statistics, including those of the Bangko Sentral ng Pilipinas, sign the financial account differently. They report assets acquired **minus** liabilities taken on. A net inflow of funds therefore appears as a **negative** number, and, apart from the small items above, the financial account **equals** the current account instead of offsetting it. The economics is identical.

#### A country is not one household

A current account deficit combines the dealings of households, firms, banks, and government. It is not the same as a government budget deficit, and much foreign borrowing may be private. Ask **who** owes the money and what they can use to repay it.

### Exit Check (Unassisted Problem & Transfer)

Use this unit's sign convention.

> [!question] Unassisted problem  
> Amounts are in millions of pesos, and payments move through residents' deposits abroad.
>
> 1. Export goods: 200
> 2. Import goods: 290
> 3. Sell services: 50
> 4. Receive remittances: 40
> 5. Pay interest to foreign lenders: 20
> 6. A local firm borrows 70 from a foreign bank
> 7. A resident buys 15 of foreign company shares
>
> Find the trade balance, current account, and financial account. Then explain how residents' claims and foreigners' claims changed.

> [!check]- Answer & Why  
> **Trade balance:** $200 + 50 - 290 = -40$.
>
> **Current account:** $-40 + 40 - 20 = -20$.
>
> **Financial account:** the settlement legs for items 1 to 5 are $-200 + 290 - 50 - 40 + 20 = +20$. The loan is $+70 - 70 = 0$. The share purchase is $-15 + 15 = 0$. The total is $+20$.
>
> **Claims:** deposits abroad changed by $200 - 290 + 50 + 40 - 20 + 70 - 15 = +35$. Adding 15 of shares, residents' assets abroad rose by 50. Liabilities to foreigners rose by 70. The difference of 20 matches the current account deficit.

> [!question] Transfer: a minister's claim  
> Last year a country spent 500 more on imports than it earned, after its government sold 500 of bonds to a foreign fund and spent the money. A minister says: "That 500 was as good as export earnings. And since the balance of payments always balances, we cannot have a crisis."
>
> This year the fund will not lend again, no other private lender appears, and the country has no spare assets abroad.
>
> (a) Book last year's events. (b) Evaluate both claims. (c) What can happen this year?

> [!check]- Answer & Why  
> **(a)** The bond sale is financial account $+500$ (IOU given) and $-500$ (deposit got). The extra imports are current account $-500$ and financial account $+500$ (deposit used up). Totals: current account $-500$, financial account $+500$.
>
> **(b)** The first claim is false. Bonds leave a debt that carries interest and must be repaid, while export earnings leave no such debt. The second claim confuses an accounting identity with the ability to keep financing a deficit.
>
> **(c)** With nothing to borrow or sell, the country can no longer pay for that deficit. Imports must fall or exports and other receipts must rise. Imports usually can fall faster, often through lower spending and recession. An emergency official loan could make the adjustment more gradual. Interest and repayments still due add to the pressure, and failing to pay them would be default. The ledger would balance in every one of these outcomes.

### Retention Anchors

**Decision triggers**

- "Who is resident?" comes first.
- "What was given, and what was got?" identifies the two legs.
- "Is this earning, or a change in who owns or owes?" picks the account.

**Invariants**

- Give is plus, get is minus.
- Every transaction's two legs sum to zero.
- In this unit's convention, a current account deficit is matched by an equal financial account surplus.

**Error traps**

| Trap | Correction |
| --- | --- |
| Foreign investment counts as export earnings | It is a financial account entry that creates a foreign claim |
| Trade balance equals current account | Income and transfers also count |
| A deficit is automatically a loss | Look at what was received and what it can earn |
| A balanced ledger rules out crisis | Lost financing can force a painful adjustment |
| A negative financial account always means money left | Check the sign convention first |

## Saving, Investment, and the External Balance

## Saving, Investment, and the External Balance

### Advance Organizer

**Where this sits:** Chapter 5, The Balance of Payments. The ledger showed *how* cross-border transactions are recorded. This unit asks *why* a country as a whole ends up borrowing from the rest of the world or lending to it.

**Two refreshers:**

- **Government budgets (ch02.it06):** a government can raise or lower total demand by changing its purchases or its taxes.
- **The balance-of-payments ledger (ch05.it02):** each transaction is recorded twice, so a current account deficit is matched by borrowing from foreigners or selling assets to them.

**The link back to Spending Is Income (ch02.it02):** what one person spends, another receives. So gross domestic product (GDP), the value of what a country produces, can be counted as spending or as income. That double view drives this whole unit.

**The problem it solves:** when a country runs a large deficit with the rest of the world, is the cause "too many imports", government borrowing, or something else?

> [!question] Entry Prediction  
> In 2009, during a deep recession, the US government's budget deficit became far larger than it had been in 2005. Commit to one answer before opening. Compared with 2005, did the US **current account** deficit:
>
> (a) widen by about as much as the budget deficit did,  
> (b) widen, but by less, or  
> (c) shrink?

> [!check]- Answer & Why  
> **(c) It shrank**, from about 6% of GDP to about 3%. The government deficit went from about 3% of GDP to about 13%, while the private sector swung from spending more than it saved to a surplus of about 10%.  
> [stlouisfed](https://www.stlouisfed.org/on-the-economy/2016/march/how-has-current-account-us-changed)  
> **Why:** the government is only one part of the country. Households and firms cut spending and investment so sharply that their swing outweighed the government's.

---

### Concrete-to-Abstract Model

#### Two episodes that seem to disagree

**The 1980s.** Between 1980 and 1986, the US federal budget deficit rose from 2.7% to 5% of GDP, and the current account deficit went from zero to 3.5%. People called them the "twin deficits". [scribd](https://www.scribd.com/document/539690264/2iie2644)

**The late 1990s.** From 1997 to 2000, the current account deficit grew by almost 3 percentage points of GDP, even as the federal budget moved from a small deficit to a surplus of 2.5%. The twins went in opposite directions. [fraser.stlouisfed.org](https://fraser.stlouisfed.org/files/docs/publications/ERP/pages/8854_2000-2004.pdf)

One model has to explain both.

#### A small economy with round numbers

Isla produces 1,000 billion of output in a year. For now, it receives no income or gifts from abroad.

| Spending on Isla's output | Symbol | Billions |
| --- | --- | --- |
| Household consumption | $C$ | 650 |
| Investment (new machines, buildings, inventories) | $I$ | 200 |
| Government purchases | $G$ | 200 |
| Exports | $X$ | +250 |
| Imports | $M$ | −300 |
| **GDP** | $Y$ | **1,000** |

This is the **open-economy GDP identity**, meaning the GDP equation for a country that trades:

$$
Y = C + I + G + (X - M)
$$

An *identity* is an equation that is true by the way its terms are defined. $X - M$ is the trade balance, also called **net exports** ($NX$). In Isla, $NX = -50$.

#### Misconception 1: "Imports subtract from what a country produces"

Suppose an Isla household buys a phone made abroad for 500. To keep it simple, assume no local shop markup.

| What gets recorded | Change |
| --- | --- |
| Consumption $C$ | +500 |
| Imports $M$ | +500, entered with a minus sign |
| **GDP** | **0** |

The minus sign **removes foreign production that was already counted** inside $C$, $I$ or $G$. It does not destroy any Isla output.

**Boundary:** imports can still matter for production. If buyers *switch* from a local phone to a foreign one, local output may fall. That is a change in behavior, which the minus sign by itself does not show.

#### From output to saving

**National saving** ($S$) is the income a country does not use up on consumption or government purchases. In Isla:

$$
S = Y - C - G = 1000 - 650 - 200 = 150
$$

(This textbook version treats all government purchases as used up, including public construction.)

Now derive the key result:

| Step | Equation | Reason |
| --- | --- | --- |
| 1 | $Y = C + I + G + NX$ | GDP identity |
| 2 | $Y - C - G = I + NX$ | Subtract $C + G$ from both sides |
| 3 | $S = I + NX$ | Definition of national saving |
| 4 | $S - I = NX$ | Subtract $I$ |

$S - I$ is the **saving–investment gap**. Isla saves 150 but invests 200. The gap is −50, exactly its trade balance.

#### Extending to the current account

The current account also counts net income and transfers from abroad (call this $NF$), such as interest received and money sent home by family members overseas:

$$
CA = NX + NF
$$

Residents' income is then $Y + NF$, so $S = Y + NF - C - G$. Repeating the steps gives:

$$
\boxed{S - I = CA}
$$

#### Splitting saving into private and government parts

Let $T$ be taxes minus the payments government sends to households, such as pensions.

- Private saving: $S_p = Y + NF - T - C$
- Government saving, which is the budget balance: $T - G$

Adding them gives $S$, because $T$ cancels out. Therefore:

$$
CA = (S_p - I) + (T - G)
$$

```mermaid
flowchart TD
    A["Private sector gap<br/>private saving minus investment"] --> C["National saving minus investment<br/>S - I"]
    B["Government budget balance<br/>T - G"] --> C
    C -->|"equals by definition"| D["Current account<br/>CA = NX + NF"]
    D -->|"if CA is negative"| E["Borrow from abroad<br/>or sell assets to foreigners"]
    D -->|"if CA is positive"| F["Lend abroad<br/>or buy foreign assets"]
```

**The invariant:** a current account deficit means the country is investing more than it saves. Foreign funds fill the gap.

**Two cautions:**

- The identity says what must add up. It does **not** say which item caused the others to move.
- National saving is not a pile of deposits waiting for banks to lend out. Banks create deposits when they lend. Saving here means **income not used up**.

#### Check the episodes

| US, approximate % of GDP | Private gap $(S_p - I)$ | Government $(T - G)$ | Current account |
| --- | --- | --- | --- |
| 2005 | −3 | −3 | −6 |
| 2009 | +10 | −13 | −3 |

Both rows add up. To explain a change, you need to track **both** columns.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the government spends more

Isla now receives $NF = +20$ from abroad, and $T = 170$. Its other starting numbers are unchanged.

**Step 1: find the starting position.**

| Item | Calculation | Value |
| --- | --- | --- |
| Current account | $-50 + 20$ | −30 |
| Private saving | $1000 + 20 - 170 - 650$ | 200 |
| Private gap | $200 - 200$ | 0 |
| Government balance | $170 - 200$ | −30 |

The private sector is in balance, so the whole external gap matches the government deficit.

**Step 2: apply a shock.** Government purchases rise by 40, with tax collections held unchanged. The government balance changes by −40.

**Step 3: ask how the private sector responds.** Assume we observe the following:

- Private saving rises by 15. Government purchases become people's income, and they save part of the extra.
- Investment falls by 5. Higher interest rates discourage some projects.

**Step 4: add up the changes.** The symbol $\Delta$ means "change in".

$$
\Delta CA = \Delta S_p - \Delta I + \Delta(T - G) = 15 - (-5) + (-40) = -20
$$

**Step 5: interpret.** The current account deficit widens from 30 to 50. The government balance worsened by 40, but the current account worsened by only 20. Higher private saving and lower investment absorbed the rest. Part of the extra income also goes on imports, which is one route by which the deficit widens.

#### Faded example: an investment boom

A country starts with private saving of 180, investment of 160, a government **surplus** of 10, and $NF = 0$.

**Step 1 (done):** $CA = (180 - 160) + 10 = +30$.

**Step 2 (done):** firms start a building boom. Investment rises by 60. Private saving rises by 10. Higher tax revenue raises the government surplus by 15.

> [!question] Your turn  
> **Step 3:** calculate the change in the current account and its new level.  
> **Step 4:** did the government cause the change?

> [!check]- Answer & Why  
> **Step 3:** $\Delta CA = 10 - 60 + 15 = -35$, so the new $CA = 30 - 35 = -5$.
>
> **Step 4:** no. The government balance *improved*. Investment grew by much more than private and government saving combined, so a surplus became a deficit. This has the same pattern of signs on the budget and current account as the late 1990s.

#### Misconception 2: "A bigger budget deficit widens the trade deficit one-for-one"

The **twin-deficit link** is the channel by which a lower government balance tends to lower the current account, **other things equal**.

It is one-for-one only if $S_p - I$ does not change (and, for the *trade* deficit, $NF$ does not change either).

| Private response to 40 more government deficit | Change in $CA$ |
| --- | --- |
| Private gap unchanged | −40 |
| Private gap rises by 20 | −20 |
| Private gap rises by 40 | 0 |
| Private gap rises by 60, as in a severe slump | +20 |

#### Misconception 3: "A trade deficit is money lost"

The country receives goods and services for what it pays. A current account deficit means it is borrowing or selling assets to spend or invest more than its income allows.

Whether that is wise depends on the use and the terms. Borrowing for equipment that raises potential output can help to repay the debt. Borrowing for spending that adds no future income leaves the bill without that extra help. Rising deficits can reflect strong investment: a St. Louis Fed review of large deficit episodes found investment spending played a key part. A surplus is not automatically good either, since it can reflect collapsing investment in a slump. [files.stlouisfed.org](https://files.stlouisfed.org/files/htdocs/datatrends/pdfs/iet/20010501/cover.pdf)

---

### Exit Check (Production & Transfer)

> [!question] A. Causal explanation  
> A country's government deficit rises during a recession, yet its current account deficit shrinks. Explain how both can happen, using the identity **and** a causal story.

> [!check]- Answer & Why  
> **Identity:** $CA = (S_p - I) + (T - G)$. The current account can improve while $T - G$ falls if $S_p - I$ rises by more.
>
> **Causal story:** in a recession, worried households save a larger share of income and firms cancel investment. Weaker spending also reduces imports. Meanwhile tax revenue falls and support payments rise automatically, widening the budget deficit. If the private adjustment is larger, the current account improves.
>
> **Why both parts matter:** the identity checks that the story adds up. The behavior explains why the numbers moved. Higher private saving does not guarantee higher *national* saving: the paradox of thrift and falling tax revenue can offset it. Here, falling investment is a large part of the improvement.

> [!question] B. New application: a tariff dispute  
> A minister says: "A tariff (a tax on imports) will cut imports by 30, so our current account will improve by 30."
>
> After the tariff, imports do fall by 30. The government balance improves by 10, private saving falls by 4, and investment falls by 2. $NF$ is unchanged.
>
> 1. By how much does the current account change?
> 2. What must have happened to exports?
> 3. What was wrong with the minister's reasoning?

> [!check]- Answer & Why
>
> 1. $\Delta CA = \Delta S_p - \Delta I + \Delta(T - G) = -4 - (-2) + 10 = +8$. It improves by 8, not 30.
> 2. $\Delta CA = \Delta X - \Delta M$, so $8 = \Delta X - (-30)$. This gives $\Delta X = -22$. **Exports fell by 22.**
> 3. The minister held exports and everything else fixed. A tariff changes the current account only as far as it changes saving minus investment (with $NF$ unchanged, this is also the trade balance).
>
> The identity does not say *why* exports fell. Possible reasons include costlier imported parts for exporters or retaliation by trading partners. Those need their own evidence.

---

### Retention Anchors

**Core primitives**

- **Open-economy GDP identity:** $Y = C + I + G + X - M$
- **National saving:** $S = Y + NF - C - G$
- **Saving–investment gap:** $S - I = CA$
- **Two-sector split:** $CA = (S_p - I) + (T - G)$

**Causal edges, each with other things equal**

- Government balance falls → current account falls.
- Investment rises → current account falls.
- Private saving rises → current account rises.

**Boundary conditions**

- An identity is bookkeeping, not proof of cause.
- "Other things equal" often fails, especially in booms and slumps.
- $S - I$ equals the *trade* balance only when $NF = 0$.
- Published data may not add up exactly because of measurement error.
- A deficit is neither a loss nor automatically safe. Ask what it funds and on what terms.

**When you meet a new shock, ask:** what happens to private saving, investment and the government balance?

**Next:** *From Flows to Fragility* asks what happens when these yearly flows accumulate into a country's foreign asset position.

**Sources:**

- [St. Louis Fed: How has the US current account changed?](https://www.stlouisfed.org/on-the-economy/2016/march/how-has-current-account-us-changed)
- [Peterson Institute: Is the US trade deficit sustainable? (chapter preview)](https://www.scribd.com/document/539690264/2iie2644)
- [Economic Report of the President, 2004 (excerpt)](https://fraser.stlouisfed.org/files/docs/publications/ERP/pages/8854_2000-2004.pdf)
- [St. Louis Fed: What drives large current account deficits?](https://files.stlouisfed.org/files/htdocs/datatrends/pdfs/iet/20010501/cover.pdf)

## From Flows to Fragility: The Foreign Asset Position

## From Flows to Fragility: The Foreign Asset Position

*Nerida, Lago, Sela and Orrin are invented countries with invented numbers. Figures for real countries are cited.*

### Advance Organizer

At the end of 2000, Argentina's government debt was just under 50 percent of GDP, which did not look especially large. Most of it was owed in dollars. The ratio went from 63 percent at end-2001 to about 135 percent at end-2002. The size of a debt alone did not show how fragile it was. [elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781589063808/ch003.xml)[elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781589063594/ch05.xml)

The ledger recorded what happened **during** a period. This unit asks what a country owns and owes **at a point in time**, and how easily that could turn into trouble.

**Two refreshers**

- **Stocks and flows:** a flow is the water running through the tap over a period, and a stock is the water in the tub at one moment.
- **Balance-of-payments ledger:** a current-account deficit is financed by borrowing from foreigners or selling them assets, and a surplus adds to claims on them.

**Words you need**

| Word | Plain meaning |
| --- | --- |
| Resident | A person, firm or government based in the country |
| Share | A slice of ownership in a business, with no fixed repayment |
| Bond | A tradable IOU with set repayments |
| Foreign currency | Another economy's money, such as dollars for Nerida, which uses crowns |

> [!question] Entry Prediction  
> Nerida's residents own $20 billion of foreign shares. They owe foreigners $30 billion in dollar bonds. Foreigners also own Nerida factories worth 100 billion crowns.
>
> All year, the current account is exactly zero, with no new lending or borrowing. But the price of one dollar rises from 10 crowns to 15.
>
> Does Nerida's overall position with the rest of the world (a) stay the same, (b) improve, or (c) worsen? Commit before opening.

> [!check]- Answer & Why  
> **(c) It worsens.** The foreign shares are worth more crowns, but so are the dollar debts, and the dollar debts are larger. The full calculation is below.

### Intuition to Formalism

#### Start with one family

A family owns shares worth 100 and owes 60. Its net worth is 40.

The share price then falls, and the shares are now worth 70. The family bought nothing, sold nothing and borrowed nothing, yet its net worth is now 10.

**Net worth can change without any new transaction.** A country's foreign position works the same way in this respect.

#### Concept 1: Net international investment position

The **net international investment position (NIIP)** is what a country's residents own in financial claims on the rest of the world, minus what they owe to it.

$$
\text{NIIP}=\text{foreign assets}-\text{foreign liabilities}
$$

It is a **stock**. A positive number means a net creditor, and a negative number means a net debtor. "Liabilities" here include foreign-owned shares and businesses, not only loans.

#### Worked example: Nerida's quiet year

| Item (billion crowns) | Dollar costs 10 | Dollar costs 15 |
| --- | --- | --- |
| Foreign shares owned ($20bn) | 200 | 300 |
| Dollar bonds owed ($30bn) | 300 | 450 |
| Foreign-owned factories (set in crowns) | 100 | 100 |
| **NIIP** | **−200** | **−250** |

1. **Convert everything into one money.** You cannot subtract dollars from crowns.
2. **Revalue only what is fixed in dollars.** The factory value is held at 100 crowns, to isolate the currency effect.
3. **Subtract liabilities from assets.** At the start, $200-(300+100)=-200$. At the end, $300-(450+100)=-250$.
4. **Compare with the economy's size.** If GDP stays at 1,000 billion crowns, the NIIP moves from −20% to −25% of GDP, a fall of 5 percentage points.

A shortcut for the currency effect alone:

$$
\Delta\text{NIIP}=(\text{dollar assets}-\text{dollar liabilities})\times\Delta(\text{price of a dollar})
$$

Here $\Delta$ means "change in", so $(20-30)\times 5=-50$ billion crowns.

> [!question] Checkpoint: your turn  
> Change one thing. Nerida's foreign shares are worth $45 billion instead of $20 billion. Find the change in NIIP when the dollar goes from 10 to 15 crowns.

> [!check]- Answer & Why  
> Net dollar holdings are $45-30=+15$ billion dollars. The change is $15\times 5=+75$ billion crowns, so the position **improves**.
>
> The same price move helps or hurts depending on whether dollar assets or dollar liabilities are larger.

#### Concept 2: Valuation effects

A **valuation effect** is a change in the value of assets or liabilities a country already has. It can come from market prices (shares, bonds) or from the price of one money in another.

```mermaid
flowchart TD
    A["NIIP at start of period (stock)"] --> E["NIIP at end of period (stock)"]
    B["New net lending or borrowing (flow)"] --> E
    C["Valuation effects: market prices and currency prices"] --> E
    D["Other changes, such as a debt written off"] --> E
    E --> F["Fragility check"]
    F --> G["Which values can move?"]
    F --> H["Which money is owed?"]
    F --> I["When is it due?"]
```

The rule that always holds:

$$
\text{NIIP}_{end}=\text{NIIP}_{start}+\text{net new lending}+\text{valuation effects}+\text{other changes}
$$

Net new borrowing counts as negative lending. In the ledger, net new lending mirrors the current-account balance, apart from small items and measurement gaps. Official statisticians likewise attribute position changes to transactions, valuation changes, and other volume changes. [fred.stlouisfed.org](https://fred.stlouisfed.org/series/IIPUSNETIQ)

#### A real quarter: United States, July to September 2026

The US position was –$23.18 trillion at the end of the third quarter, against –$22.43 trillion three months earlier. That is a fall of about $757 billion. [bea](https://www.bea.gov/data/intl-trade-investment/international-transactions)

Measured net borrowing through financial transactions was $491.9 billion. By my subtraction, about $265 billion of the fall was **not** new borrowing. [bea](https://bea.gov/news/2026/us-international-transactions-and-investment-position-3rd-quarter-2026)

> [!question] Faded example: what did market prices do?  
> In that quarter, price changes lowered US foreign assets by $366.2 billion and lowered US liabilities by $539.5 billion.  
> [bea](https://bea.gov/news/2026/us-international-transactions-and-investment-position-3rd-quarter-2026)  
> Step 1: Net effect = change in assets − change in liabilities = ?  
> Step 2: Did price changes help or hurt the net position?

> [!check]- Answer & Why  
> $(-366.2)-(-539.5)=+173.3$ billion dollars. Price changes **helped**, because what the US owes lost more value than what it owns.
>
> The position still fell, so the other items more than offset this gain. Always check both sides of the balance sheet, and do not assume all valuation effects point the same way.

### First-Principles Mechanism & Misconceptions

#### Why the position moves without trade

The NIIP records what claims are worth **now**, not what was originally paid for them. Anything that reprices an existing claim therefore moves it.

**Misconception 1: "A country's foreign position changes only through trade."**

- **Predict:** someone holding this view expects Nerida's zero-current-account year to leave its NIIP at −200.
- **Refute:** it ended at −250.
- **Repair:** the current account is one source of change. Valuation effects and other changes are the others. (The current account also includes more than trade, such as investment income.)

A related trap is "a trade deficit is simply a loss." A deficit lets residents use more than they produce, financed from abroad. Whether that pays off depends partly on the use of the funds, such as productive equipment or spending that leaves no future income.

#### Concept 3: Foreign-currency external debt

**External debt** is debt that residents owe to non-residents. Foreign-owned shares are liabilities, but they are not debt, because they promise no fixed repayment.

**Foreign-currency external debt** is external debt that must be paid in another economy's money.

|  | Owed to non-residents | Owed to residents |
| --- | --- | --- |
| **In foreign currency** | Foreign-currency external debt | Foreign-currency debt, not external |
| **In local currency** | External debt in local currency | Ordinary domestic debt |

Why does the currency matter? Suppose a borrower earns crowns and owes dollars:

$$
\text{burden in crowns}=\text{dollars owed}\times\text{crown price of a dollar}
$$

If the dollar becomes dearer, the burden grows even though no new money was borrowed.

#### The Argentina episode

Argentina had held its money at one peso per US dollar. About 90 percent of its public debt in 1996–99 was in foreign currency. [imf](https://www.imf.org/external/np/ieo/2004/arg/eng/pdf/report.pdf)

The government declared a partial default in December 2001. The one-for-one arrangement ended in early 2002, and by March the peso touched 4 per dollar. [elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781589063808/ch003.xml)[imf](https://www.imf.org/external/np/ieo/2004/arg/eng/pdf/report.pdf)

The doubling of the debt ratio had several causes: the peso's fall on foreign-currency debt, new debt issued to compensate banks, and unpaid amounts piling up. So do not credit the whole rise to the currency. Note also that the default came **before** the peso was released. [elibrary.imf.org](https://www.elibrary.imf.org/display/book/9781589063594/ch05.xml)

Public debt includes some debt owed to residents. For external debt specifically, the IMF's evaluators reported a ratio over 140 percent of GDP in 2002. [elibrary.imf.org](https://www.elibrary.imf.org/downloadpdf/display/book/9781589063808/ch004.pdf)

> [!question] Checkpoint  
> A crown-earning firm owes $2 million. How does its burden change if the dollar goes from 10 to 14 crowns? What if it also earns its sales revenue in dollars?

> [!check]- Answer & Why  
> The burden rises from 20 million to 28 million crowns, up 40%.
>
> If enough revenue arrives in dollars at the right time, the firm can pay dollars with dollars. The risk comes from the **mismatch** between the money earned and the money owed, not from the dollar label alone.

#### Due dates

A debt **falls due** on the date it must be repaid. You already know **rollover**: replacing a maturing loan with a new one. More debt due soon means more that depends on lenders agreeing again, or on the borrower finding the money quickly.

#### Boundary conditions

- **Local-currency debt is not risk-free.** Lenders can still refuse to roll over. With crown debt, the foreign lender bears the loss from a cheaper crown, and may charge for that risk.
- **A government is not simply a household.** A government with its own central bank may be able to create crowns to pay crown debts, at a possible cost in inflation. It cannot create dollars.
- **Net figures hide who is exposed.** A creditor country can contain borrowers in serious trouble, if other residents hold the assets.
- **Values are estimates.** A 2026 revision raised the US end-2025 position by $5.7 trillion, mainly from a new method for revaluing foreign direct investment in the US (foreigners' lasting stakes in US businesses). [apps.bea.gov](https://apps.bea.gov/scb/issues/2026/07-july/0726-annual-international-economic-accounts.htm)
- **Fragility is not a forecast.** It tells you which shocks would hurt, not whether or when they will happen.

### Contrasting Cases

**Misconception 2: "All external debt is equally risky."**

> [!question] Predict first  
> Lago and Sela each have GDP of 1,000 billion crowns. Each owes foreigners debt worth 400 billion crowns, and neither holds foreign assets.
>
> - **Lago:** debt is in crowns, with 20 billion due each year for 20 years.
> - **Sela:** debt is $40 billion, of which $25 billion is due this year.
>
> The dollar goes from 10 to 15 crowns. GDP in crowns is unchanged, and ignore interest. Find each country's debt ratio and the amount due this year.

> [!check]- Answer & Why
>
|  | Lago | Sela |
| --- | --- | --- |
| Debt before, % of GDP | 40% | 40% |
| Debt after, % of GDP | 40% | 60% |
| Due this year, after | 20bn crowns (2% of GDP) | 375bn crowns (37.5% of GDP) |
>
> **Refute:** identical starting ratios did not mean identical risk.
>
> **Repair:** ask three questions. What can change in value? In which money is it owed? When is it due?

**Non-example.** A Sela importer borrows dollars from a Sela bank. This is **not** external debt, because both parties are residents, and their claim and debt cancel in the national position. The importer can still be badly hurt by a dearer dollar if it earns only crowns.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a country can run a current-account surplus and still see its NIIP fall.

> [!check]- Answer & Why  
> The surplus adds new net claims. Valuation effects or other changes can subtract more than that, for example if foreign assets lose market value or foreign-currency debts become dearer. The end position includes all these changes, not only the new flow.

> [!question] 2. Discrimination  
> Classify each for Nerida:
>
> - (a) A foreign company owns a factory in Nerida.
> - (b) A foreign fund holds a Nerida government bond payable in crowns.
> - (c) A foreign fund holds a Nerida company's bond payable in dollars.
> - (d) A Nerida bank lends dollars to a Nerida firm.

> [!check]- Answer & Why
>
> - (a) A foreign liability but **not debt**, since there is no promised repayment.
> - (b) External debt in **local** currency.
> - (c) **Foreign-currency external debt**.
> - (d) Foreign-currency debt but **not external**, since both are residents.
>
> Test residency and currency separately.

> [!question] 3. Novel transfer: judge the decision  
> Orrin starts the year with an NIIP of −30 billion crowns. It runs a current-account surplus of 5 billion, all of it new net lending. Its foreign shares, worth 100 billion at the start, lose 20% of their value. Nothing else changes in value.
>
> Its government also plans to replace 20-year crown bonds held by foreigners with 1-year dollar bonds that charge a lower interest rate.
>
> (a) The finance minister says, "Our surplus proves our position improved." Evaluate. (b) What is the trade-off in the bond plan?

> [!check]- Answer & Why  
> **(a)** The claim is wrong. $-30+5-20=-45$ billion. The surplus improved the position by 5, but the price fall cost 20.
>
> **(b)** The government may save interest now. In exchange it takes on **currency risk**, since a dearer dollar raises the crown burden, and **rollover risk**, since repayment comes within a year.
>
> Swapping one debt for another of equal value leaves the NIIP unchanged on the day of the swap, ignoring fees. Fragility can rise while the headline position stays still.

> [!question] 4. Spiral link: IOUs over time  
> Sela expects enough future dollar earnings to repay its debt eventually. This year lenders refuse to roll over the $25 billion due, and Sela cannot obtain the dollars elsewhere in time. What is the problem, and how does it relate to default?

> [!check]- Answer & Why  
> It is a **liquidity** problem: the money is not available when payment is due, even if repayment would be possible over a longer period. Missing the payment would still be a **default**.
>
> In real cases, separating liquidity from **solvency** (the ability to repay at all) can be hard, because it depends on uncertain future income and prices.

### Retention Anchors

**Primitives**

- **NIIP:** foreign assets minus foreign liabilities, at one moment.
- **Valuation effect:** existing claims change in value without a new transaction.
- **Foreign-currency external debt:** owed to non-residents, payable in another money.

**Causal edges**

- Current-account surplus → new net claims → NIIP rises, other things equal.
- Dearer dollar + dollar liabilities exceeding dollar assets → NIIP falls.
- Dearer dollar + crown income + dollar debt → heavier burden.
- More debt due soon → greater dependence on rollover or quick access to money.

**Refuted**

- "Only trade moves the position." Valuation effects and other changes move it too.
- "All external debt is equally risky." Currency, due dates, and what the borrower earns and owns all matter.

**Next:** Sri Lanka 2022, where the question becomes what happens when the foreign money needed for payments runs out.

## Sri Lanka 2022: When Foreign Exchange Runs Out

## Sri Lanka 2022: When Foreign Exchange Runs Out

### Advance Organizer

**Where you are.** This unit turns the balance of payments into a survival budget. From *From Flows to Fragility*, you know that a country's foreign asset position is what it owns abroad minus what it owes, and that debt owed in foreign currency is especially fragile.

**The problem it solves.** Given what a country holds, what it must buy abroad and what it must repay, can you tell when it runs out of room, and what then has to give?

**Three terms first:**

- **Dollars** here means foreign currency, the money that overseas sellers and lenders accept. Sri Lanka's own money is the rupee.
- A **sovereign bond** is a government's tradable IOU. **Principal** is the amount borrowed, separate from the interest on it.
- The **IMF** (International Monetary Fund) is an institution funded by member countries that lends foreign currency to members in trouble, with conditions attached.

> [!question] Entry Prediction  
> It is early 2022. Sri Lanka's central bank can create rupees without limit. The country's reserve of foreign money is about $3bn, its yearly imports are over $20bn, and about $7bn of foreign-currency debt payments fall due this year.
>
> 1. Can the central bank print its way out?
> 2. What do you expect to give way?

> [!check]- Answer & Why
>
> 1. **No.** Creating rupees adds rupees. It adds no dollars, and the fuel supplier and the bondholder are owed dollars.
> 2. Reserves were run down first. Then imports were squeezed, causing shortages, and many debt payments were suspended. When dollars coming in plus dollars saved cannot cover dollars due, something on the spending or paying side must shrink.

---

### Concrete-to-Abstract Model

#### The episode

| When | What happened |
| --- | --- |
| 2019 | Bombings in April hit tourism. Large tax cuts followed late in the year. Reserves ended at $7.6bn. |
| 2020 | The pandemic wiped out tourist earnings, and the government lost access to the international bond market. |
| 2020 to Jan 2022 | Maturing bonds were repaid anyway: $1bn twice, then $500m. |
| End 2021 | Reserves were down to $3.1bn, including $1.5bn borrowed from China's central bank. |
| March 2022 | Reserves stood at about $1.93bn, with fuel and food shortages spreading. |
| 12 April 2022 | The government suspended payments to private and foreign-government lenders. [sundaytimes.lk/220327/1LKAEA2022001.pdf +2](https://sundaytimes.lk/220327/1LKAEA2022001.pdf) |

#### Primitive 1: Foreign-exchange reserves

**Foreign-exchange reserves** are the foreign-currency assets held by the central bank that it can use to make payments abroad. They are a **stock**, filled and drained by **flows**.

The headline figure (**gross** reserves) can differ sharply from what is **usable**. China's $1.5bn came through a *swap line*, an agreement between two central banks to lend each other money. It counted in Sri Lanka's reserves, but it could only be used if reserves covered three months of imports. They did not. The money was on the books and out of reach. [m.investing.com](https://m.investing.com/news/forex-news/sri-lanka-will-need-5-billion-in-next-six-months-for-essentials-prime-minister-2834191?ampMode=1)

<!-- tapestry-visual:start id=ch05.it05.v1 -->
![A tank with two inflow pipes and two outflow pipes. A small pool of usable reserves sits beside a padlocked compartment holding the borrowed swap money.](Attachments/ch05_it05_v1.jpg)
*The headline level includes water that cannot reach the outlet pipes.*
<!-- tapestry-visual:end id=ch05.it05.v1 -->

In the picture, the water level is reserves and the pipes are yearly flows. **Where the analogy breaks:** real pipes are independent, but these are not. Cutting imported fuel can reduce export earnings, and lenders may close the borrowing pipe *because* they see the level falling.

#### Primitive 2: Import cover

**Import cover** asks how long reserves would pay for imports if reserves were the only source of dollars.

$$
\text{Import cover (months)} = \frac{\text{Reserves}}{\text{Annual imports} \div 12}
$$

| End of | Gross reserves | Import cover (IMF measure) |
| --- | --- | --- |
| 2019 | $7.6bn | 5.0 months |
| 2020 | $5.7bn | 3.1 months |
| 2021 | $3.1bn | 1.5 months [sundaytimes](https://sundaytimes.lk/220327/1LKAEA2022001.pdf) |

Three months is a common rule of thumb for a minimum, not a law. Definitions also vary. The IMF divides by the *coming* year's imports of goods and services. Sri Lanka's central bank reported 1.8 months for end-2021 on its own basis. Always check what is in the numerator and the denominator. [cbsl](https://www.cbsl.gov.lk/sites/default/files/cbslweb_documents/publications/AR_2021_presentation_e.pdf)

#### Primitive 3: Sudden stop

A **sudden stop** is an abrupt halt in new money from foreign lenders and investors. Old debts still fall due, but nobody will lend the replacement, so **rollover** fails.

This is the Northern Rock problem at national scale. Northern Rock relied on funding that had to keep being renewed, and then it was not. The difference is the rescuer. The Bank of England could create pounds for Northern Rock, but no Sri Lankan institution can create dollars.

Notice the timing: market access closed in 2020, but the suspension came in 2022. Reserves filled the gap until they could not.

#### The structure

```mermaid
flowchart TD
    A["Dollars in: exports, remittances, new loans"] --> R["Usable reserves"]
    R --> B["Dollars out: imports, interest, principal due"]
    S["Sudden stop: new loans dry up"] -->|shrinks inflow| A
    R --> Q{"Can reserves absorb the shortfall?"}
    Q -->|Yes| T["Reserves fall, time is bought"]
    Q -->|No| F["Forced adjustment"]
    F --> F1["Buy less from abroad"]
    F --> F2["Find new financing"]
    F --> F3["Do not pay on time: default"]
    T -.->|lenders grow warier| S
```

#### The invariant

$$
R_{\text{end}} = R_{\text{start}} + CA + N - P
$$

- $R$ is usable reserves.
- $CA$ is the current account balance, negative for a deficit. It already includes interest, so do not count interest twice.
- $N$ is new foreign money coming in (loans and investment).
- $P$ is principal falling due.

Reserves cannot go below zero. If the arithmetic gives a negative $R_{\text{end}}$, that number is not a forecast. It is the size of the **gap** that someone is forced to close.

---

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Sri Lanka, looking ahead into 2022

These are rounded, simplified figures based on the IMF's early-2022 report. The split of debt payments into interest and principal, and the $3bn of new financing, are my illustrative assumptions. [sundaytimes](https://sundaytimes.lk/220327/1LKAEA2022001.pdf)

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Usable reserves | $3.1 - 1.5 = 1.6$bn | Locked money cannot pay a bill. |
| 2. Usable import cover | $1.6 \div (25 \div 12) \approx 0.8$ months | Shows how thin the buffer is: under a month, not 1.5. |
| 3. Current account | $18 + 6 - 25 - 2 = -3$bn | Exports 18 and remittances 6 (money sent home by workers abroad), less imports 25 and net interest and other income paid 2. |
| 4. Apply the invariant | $1.6 - 3 + 3 - 5 = -3.4$bn | New financing is 3, principal due is 5. |
| 5. Read the result | Gap of $3.4bn | Even spending every usable dollar is not enough. |

As a cross-check, IMF staff's own projection also left about $2.8bn of financing unidentified for 2022. [sundaytimes](https://sundaytimes.lk/220327/1LKAEA2022001.pdf)

#### Step 6: What closes the gap?

| Lever | What it means here | Trade-off |
| --- | --- | --- |
| **Buy less** | Cut imports by 3.4 out of 25, about 14% | Less fuel, medicine and factory inputs, so lower output |
| **Borrow more** | Credit from friendly governments or the IMF | Takes time, carries conditions, and must be repaid |
| **Pay later or less** | Suspend payments, then *restructure* (renegotiate dates, interest or amount) | Loses lenders' trust and takes years to settle |

Squeezing imports through lower spending is costly. Suppose a quarter of spending goes on imports (illustrative). Removing $3.4bn of imports then needs total spending to fall by about $13.6bn, roughly 15% of GDP. Three quarters of that cut would hit home-produced goods and jobs, before the spending multiplier makes it worse.

**What happened** was all three. Payments were suspended. Goods imports fell from $20.6bn in 2021 to $18.3bn in 2022. The IMF approved a loan of about $3bn in March 2023. The economy shrank by roughly 7% in 2022, and inflation peaked near 70%. [cbsl](https://www.cbsl.gov.lk/sites/default/files/cbslweb_documents/publications/annual_report/2022/en/9_Chapter_05.pdf)[imf](https://www.imf.org/en/news/articles/2026/10/04/pr26318-sri-lanka-imf-reaches-sla-on-7th-review-under-the-eff)

#### Faded practice: your turn

Country K has usable reserves of $4bn, imports of $36bn a year, and principal of $6bn falling due.

- **Done for you:** import cover is $4 \div 3 \approx 1.3$ months.
- **Done for you:** exports are 24, transfers 5 and interest paid 3, so $CA = 24 + 5 - 36 - 3 = -10$bn.
- **Also given:** new financing is normally $15bn, so $R_{\text{end}} = 4 - 10 + 15 - 6 = 3$bn. It is strained but paying.

> [!question] Faded step  
> A sudden stop cuts new financing to $5bn.
>
> 1. What does the invariant give for $R_{\text{end}}$, and what does that number mean?
> 2. Creditors agree to postpone $4bn of principal. By what percentage must imports still fall?

> [!check]- Answer & Why
>
> 1. $4 - 10 + 5 - 6 = -7$bn. Reserves cannot be negative, so there is a $7bn gap.
> 2. Postponement covers $4bn, leaving $3bn. That is $3 \div 36 \approx 8.3\%$ of imports.
>
> This assumes exports hold up and leaves reserves at **zero**. A real plan needs a buffer, so the adjustment would have to be larger.

#### Misconception repair 1: "A country can print money to pay for imports and foreign debt"

It can print **its own** money. During 2020 and 2021, Sri Lanka's central bank directly financed large budget deficits, and the dollars still ran out. [sundaytimes](https://sundaytimes.lk/220327/1LKAEA2022001.pdf)

Follow the balance sheets. When the central bank lends new rupees to the government, it gains a rupee claim and issues rupee money. No dollar asset appears. Commercial banks are the same: they do not merely pass on existing deposits, since a new loan *creates* a deposit. But a rupee loan creates a **rupee** deposit.

New rupees can be used to bid for dollars, but the bidding adds no dollars to the country. It can add to inflation.

**Boundary:** a government owing debt in its own currency can create the money to repay it, at the risk of inflation. That protection does not extend to dollar debt.

This is also why a government is not simply a big household. It can tax, and it can create its own currency. No court can sell off a country to repay lenders, so debts get renegotiated. And national spending cuts shrink national income. Still, none of those powers manufactures foreign currency.

#### Misconception repair 2: "Reserves are a rainy-day fund for anything"

- **They are not spare government cash.** They sit on the central bank's balance sheet with liabilities against them. To obtain them, the government normally has to give something in exchange.
- **They are for foreign payments.** A teacher's salary is paid in rupees.
- **Some may be borrowed or locked**, like the China swap.
- **Each dollar is spent once.** The authorities used most of their reserves on external debt payments, hoping to preserve their standing with lenders. Those dollars were then unavailable for fuel. [imf](https://www.imf.org/-/media/files/publications/wp/2025/english/wpiea2025175-source-pdf.pdf)

#### A related trap: "A trade deficit is a loss"

It is not a loss in itself. The country receives goods now and pays by borrowing or selling assets. That can be sensible if the funds are stable and build future earning power. Sri Lanka's danger was the combination of foreign-currency debt coming due, a thin buffer and lenders who stopped.

---

### Exit Check (Production & Transfer)

> [!question] Explain the chain  
> Sri Lanka lost bond market access in 2020 but suspended payments in April 2022. In three or four causal links, explain what filled the interval and why waiting left fewer choices.

> [!check]- Answer & Why  
> Lenders stopped supplying new dollars → maturing bonds and the current account deficit had to be met from reserves and patchwork support → reserves and import cover collapsed → with no buffer left, the adjustment had to fall at once on imports and on payments to creditors.
>
> Waiting mattered because reserves are what let a country adjust gradually or negotiate calmly. Spending them on repayments postponed the problem without removing it.

> [!question] New case: Veldania  
> Veldania reports gross reserves of $9bn. This includes a $3bn swap usable only when gross reserves cover at least three months of imports. Imports are $48bn a year, the current account deficit is $5bn, and $7bn of principal falls due. New foreign financing drops from $11bn to $3bn.
>
> The finance minister says: "Reserves of $9bn exceed our $7bn repayment, and the central bank can print whatever else we need."
>
> 1. Assess the claim with numbers.
> 2. Name the ways to close any gap.
> 3. What further judgment decides whether a temporary loan is enough?

> [!check]- Answer & Why
>
> 1. Monthly imports are $4bn, so gross cover is 2.25 months. The swap is locked and usable reserves are $6bn, or 1.5 months. Then $R_{\text{end}} = 6 - 5 + 3 - 7 = -3$bn. The minister compares reserves with the bond alone, forgetting the deficit and the locked money. Printing local currency supplies none of the missing $3bn.
> 2. Raise at least $3bn through some mix of lower imports (or higher exports), additional financing and postponed payments. More than $3bn is needed to keep any buffer.
> 3. **Liquidity or solvency**, the question from Silicon Valley Bank. If Veldania can repay over time, a bridging loan may work. If its debt exceeds what it can realistically service, new loans only delay the problem, and restructuring is needed. The one-year budget shows a cash gap but cannot settle this alone.

**Epilogue.** By late 2026, the IMF described Sri Lanka's debt restructuring as largely complete, with gross reserves of $6.9bn at end-September. It also judged that debt risks remain high. [cbsl](https://www.cbsl.gov.lk/en/node/21260)

---

### Retention Anchors

**Core primitives**

- **Foreign-exchange reserves:** the central bank's stock of foreign-currency assets. Check how much is actually usable.
- **Import cover:** reserves divided by monthly imports.
- **Sudden stop:** new foreign money halts while old obligations remain.

**Causal edges**

- Deficit plus principal due, minus new financing → reserves drain.
- Buffer exhausted → spend less abroad, find financing or miss payments.
- Printing local currency → more local money, but no new foreign currency.
- Sharp import cuts → shortages and lower output.

**Boundary conditions**

- The constraint bites hardest when obligations are in **foreign** currency.
- A reserve number means little without imports, debt falling due and usability beside it.
- A deficit becomes dangerous through how it is financed and whether that financing can stop.
- Running out of cash does not by itself prove insolvency.

## Chapter 5 Synthesis: The Balance of Payments

**The chapter in one line:** find out what was exchanged, how it was paid for, what it left behind, and whether payments can still be met if new money stops.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SI["Private saving, investment, government balance"] -. "same number: S - I" .- CA["Current account"]
    TR["Trade, income and transfers"] -- "add up to" --> CA
    CA -- "deficit" --> FIN["Financial account: borrow or sell assets"]
    FIN -- "new net liabilities" --> NIIP["NIIP falls"]
    VAL["Exchange rate and asset price changes"] -- "revalue existing claims" --> NIIP
    FIN --> USE["Use of funds"]
    USE -- "earnings compared with cost" --> REP["Ability to repay"]
    FIN --> TERMS["Currency, due dates, interest rate"]
    TERMS --> REP
    TERMS -- "debt falling due" --> DRAIN["Pressure on usable reserves"]
    CA -- "deficit needs foreign money" --> DRAIN
    STOP["Sudden stop: new financing halts"] --> DRAIN
    DRAIN -- "buffer exhausted" --> ADJ["Spend less abroad, find finance, or miss payments"]
    ADJ -- "import cuts raise the balance" --> TR
```

The dotted line is an accounting identity. It shows two views of one number, not which one caused the other.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when asking | Use the second when asking | Failure mode |
| --- | --- | --- | --- |
| **Trade balance** vs **current account** | Do exports cover imports? | What is the balance after income and transfers too? | Treating a trade deficit as the whole borrowing need |
| **Current account** vs **financial account** | What was earned and spent? | How did ownership and debts change? | Counting foreign investment as export earnings |
| **Current account deficit** vs **government deficit** | Is the whole nation investing more than it saves? | Is the government spending more than its revenue? | Assuming one always causes the other |
| **Current account** vs **NIIP** | What flowed during the year? | What is the net position on a given date? | Assuming a balanced year leaves NIIP unchanged |
| **NIIP** vs **external debt** | What are all foreign assets minus all liabilities? | What debt is owed to non-residents? | Ignoring equity, assets, or who holds them |
| **Transaction** vs **valuation effect** | Was something exchanged? | Did an existing claim change in value? | Inventing a flow to explain every NIIP change |
| **Running out of cash** vs **insolvency** | Can payment be made now? | Can obligations be met over time? | Treating a missed payment as proof of insolvency |
| **Identity** vs **causal claim** | Do the accounts add up? | What changed, and what else responded? | Reading $CA = S - I$ as proof that low saving caused a deficit |

### Interleaved Practice Set

Try each one before opening the answer. Use this chapter's sign convention and ignore the capital account and measurement errors.

> [!question] 1. The missing saver  
> In one year, Tala has exports of 80, imports of 110, net income from abroad of −10 and net transfers of +15. Investment is 60 and the government balance $(T - G)$ is −15.
>
> a) A commentator says, "Tala must obtain 30 in net foreign financing." Is that right?  
> b) Find national saving and private saving.

> [!check]- Answer & Why  
> **a) No, it is 25.** The trade balance is $80 - 110 = -30$. The current account is $-30 - 10 + 15 = -25$, so the financial account is +25.
>
> **b)** National saving is $S = I + CA = 60 - 25 = 35$. Since $S = S_p + (T - G)$, private saving is $35 - (-15) = 50$.
>
> Private saving falls short of investment by 10, and the government balance adds a further shortfall of 15. This shows where the gap sits in the accounts, but does not by itself show what caused it.

> [!question] 2. The quiet year  
> A country holds USD 20 bn of foreign assets and owes USD 50 bn to foreigners, all in dollars. During the year its current account is zero and there are no other changes to these amounts. Its currency moves from 10 to 15 crowns per dollar.
>
> What happens to NIIP, measured in crowns? Is anyone necessarily in more trouble?

> [!check]- Answer & Why  
> NIIP goes from $(20 - 50) \times 10 = -300$ bn crowns to $(20 - 50) \times 15 = -450$ bn crowns. It falls by **150 bn crowns** with no new borrowing. In dollars it stays at −30 bn.
>
> Trouble depends on who holds what. A firm that earns crowns and owes dollars now has a heavier burden. An exporter that earns dollars may be largely protected. Assets held by one party do not automatically pay another party's debts.

> [!question] 3. The reserve headline  
> A central bank reports reserves of USD 9 bn, but only USD 6 bn is usable. Monthly imports are USD 1.5 bn. Next year the current account deficit is expected to be USD 4 bn (interest included) and principal due is USD 5 bn. Normally USD 8 bn of new financing arrives. Assume any shortfall is met from reserves.
>
> a) What is usable import cover?  
> b) What happens with normal financing, and with none?  
> c) Would printing local currency solve the second case?

> [!check]- Answer & Why  
> **a)** $6 / 1.5 = 4$ months. The headline figure would wrongly suggest 6.
>
> **b)** With normal financing, reserves drain by $4 + 5 - 8 = 1$, leaving USD 5 bn usable. With none, the need is USD 9 bn against USD 6 bn, a **gap of USD 3 bn**. Something must change: less spending abroad, other financing or missed payments.
>
> **c)** No. It creates local money, not dollars.
>
> Note that principal is a financial account payment. It is not part of the current account deficit, but it still needs foreign currency.

> [!question] 4. The "improved" economy  
> Two countries each have a current account deficit of 5% of GDP. **North** receives mostly foreign equity investment that builds export capacity. **South's** government borrows short-term in foreign currency to pay salaries.
>
> A year later, lending to South stops and its deficit shrinks to 1% because imports collapse. A minister says South is now stronger than North. Assess this.

> [!check]- Answer & Why  
> The smaller deficit alone does not show strength. South may have been **forced** to spend less abroad, with shortages and lower output. Its old debts also remain.
>
> North's position looks less exposed because equity has no fixed repayment date and the investment may raise future earnings. It is not automatically safe: the projects could fail, and foreign owners will claim part of the profits.
>
> Compare the four questions: how big, paid for how, used for what, and repaid from what.

### Novel Transfer Challenge

> [!question] The island gas boom  
> An island has GDP of USD 10 bn and starts with balanced external accounts. In one year:
>
> - A foreign company makes a USD 2 bn equity investment in a gas plant, all spent on imported equipment.
> - The government takes a one-year USD 1 bn foreign loan at 8% and pays it out as salaries, which are all spent on extra imports.
>
> The government says, "Gas exports of USD 1.5 bn a year will start in three years, so repayment is no concern."
>
> a) Find the change in the current account, the financial account and NIIP, assuming no valuation changes.  
> b) Which part of the financing is more dangerous?  
> c) What is wrong with the government's claim?  
> d) When the loan falls due, usable reserves are USD 0.6 bn. Lenders refuse to renew it and other external flows are balanced. What is the gap?

> [!check]- Answer & Why  
> **a)** The current account moves to **−3 bn**, or 30% of GDP. The financial account is **+3 bn**, and NIIP falls by 3 bn.
>
> **b)** The **government loan**. It is due in one year, is in foreign currency and funds spending that creates no evident new earnings. The equity investment carries no fixed repayment, although the island could still suffer if construction stops.
>
> **c)** It has at least three problems:
>
> - **Timing:** the loan is due in one year, while exports start in three.
> - **Ownership:** export revenue is not government revenue. Some goes to costs and to the foreign owner.
> - **Uncertainty:** delays or lower gas prices could shrink the earnings.
>
> **d)** Principal plus interest is $1 + 0.08 = 1.08$ bn. The gap is $1.08 - 0.6 = 0.48$, or **USD 0.48 bn**. The island needs other financing or must cut other foreign spending, or it will miss part of the payment. A promising future project does not by itself provide dollars today.


# Exchange-Rate Regimes and Currency Crises

## Black Wednesday 1992: What Was Britain Defending?

## Black Wednesday 1992: What Was Britain Defending?

### Advance Organizer

**Where you are:** Chapter 6 of 9, Exchange-Rate Regimes and Currency Crises. The last chapter followed money across borders and showed what happens when foreign currency runs out. This chapter asks what governments promise about the **price** of their currency.

**What you bring:**

- **Percent versus percentage points:** a percent change is measured against a starting value, while percentage points are the plain gap between two percentages.
- **Sri Lanka 2022:** a country can run short of the foreign currency it needs to pay for imports and debts.
- **The balance-of-payments ledger:** every cross-border purchase of goods or assets has a matching record of how it was paid for.

**The problem this unit solves:** a headline says a currency "rose", "fell" or "broke its peg". You need to know which currency moved, who is better or worse off, and what had been promised.

**The episode:** on 16 September 1992, Britain gave up a promise about the pound. At 7.40pm, the finance minister, Norman Lamont, announced on television that Britain was leaving the **Exchange Rate Mechanism (ERM)**, a European arrangement for keeping currencies close to one another. The day became known as Black Wednesday. [econlib](https://www.econlib.org/wednesday-black-and-white/)

> [!question] Entry Prediction  
> Commit to both answers before reading on.
>
> 1. A quote moves from 100 yen per US dollar to 125 yen per US dollar. Did the yen get stronger or weaker?
> 2. Britain had promised to keep the pound near a certain value in German money. Did that mean nobody could trade pounds at any other price?

> [!check]- Answer & Why
>
> 1. **Weaker.** One dollar now costs more yen, so each yen buys less of a dollar. The bigger number describes the dollar, which is the thing being priced.
> 2. **No.** The promise was made by the government. People still bought and sold pounds in a market, and that market could push against the promised limit. Britain could also withdraw the promise, and it did.

---

### Concrete-to-Abstract Model

#### Step 1: A concrete purchase

A London dealer orders a German car. Its price is 29,500 **Deutsche Marks (DM)**, Germany's currency at the time. The dealer earns pounds (also called **sterling**), so what matters is the price of marks.

| Marks per pound | Car costs the dealer | What happened to the pound |
| --- | --- | --- |
| 2.95 | £10,000 | Starting point |
| 2.50 | £11,800 | Buys fewer marks, so it is weaker |

The German price tag never changed. The car became £1,800 dearer only because the price of one currency in terms of the other changed.

That price is the **nominal exchange rate**: how many units of one currency trade for one unit of another. "Nominal" means the number on the screen, with no adjustment for what each money can buy at home.

#### Step 2: Read it in both directions

The same fact can be quoted two ways, and each is one divided by the other:

$$
\text{pounds per mark} = \frac{1}{\text{marks per pound}}
$$

| Quote | Before | After | Reading |
| --- | --- | --- | --- |
| Marks per pound | 2.95 | 2.50 | A pound costs fewer marks |
| Pounds per mark | 0.339 | 0.400 | A mark costs more pounds |

**Reading rule:** in "X per Y", the number is the price of **one Y**, paid in X. If the number rises, Y has become more expensive.

- **Appreciation:** a currency now buys more of another currency. It got stronger.
- **Depreciation:** a currency now buys less of another currency. It got weaker.

In any pair, one currency's appreciation is the other's depreciation.

#### Step 3: Who gains and who loses

Suppose the pound depreciates against the mark, and sellers keep the price tags in their own currency unchanged.

| Person | Effect | Why |
| --- | --- | --- |
| British buyer of German goods | Loses | Needs more pounds for the same marks |
| British seller to Germany | Gains | Pound price looks cheaper to Germans |
| German visitor to London | Gains | Each mark buys more pounds |
| British visitor to Berlin | Loses | Each pound buys fewer marks |

So "weak" does not mean bad for everyone, and "strong" does not mean good for everyone.

#### Step 4: Where the price comes from

This price is set where demand meets supply, and the balance-of-payments ledger tells you who is on each side.

```mermaid
flowchart LR
    A["Foreigners buying British<br/>goods, services and assets"] -->|demand pounds| M{{"Market for pounds"}}
    B["Britons buying foreign<br/>goods, services and assets"] -->|supply pounds| M
    M --> R["Market exchange rate"]
    P["Peg: a promise about<br/>where the rate will stay"] -.->|sets a target for| R
```

If Britons want to supply more pounds than others want to buy at today's rate, the rate tends to fall.

A current account deficit is not by itself a loss. Britons receive goods and services, and the gap is financed by borrowing or by selling assets. When foreigners want those British assets, their demand for pounds can support the rate. If they stop wanting them at that rate, pressure builds.

#### Step 5: What a peg promises

An **exchange-rate peg** is a commitment by a government or central bank to keep its currency's exchange rate at a stated number, or inside a stated range, against a chosen currency. The range is called a **band**, its middle is the **central rate**, and the chosen currency is the **anchor**.

Britain joined on 8 October 1990 at a central rate of DM 2.95, with a band of roughly 6 percent either side. That allowed the pound to move between about DM 2.77 and DM 3.13. [api.parliament.uk](https://api.parliament.uk/historic-hansard/written-answers/1992/may/20/exchange-rates)[port](https://www.port.ac.uk/news-events-and-blogs/blogs/democratic-citizenship/why-black-wednesday-still-matters-it-was-the-start-of-markets-telling-politicians-what-to-do)

**The pound's promised band against the mark (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 160" width="100%" role="img" aria-label="Number line of marks per pound showing the band from 2.77 to 3.13, with 14 September inside it and 18 September below it">  
<title>Sterling band in marks per pound (svg_diagram)</title>  
<rect x="226" y="56" width="186" height="32" fill="currentColor" opacity="0.15" />  
<line x1="30" y1="72" x2="450" y2="72" stroke="currentColor" stroke-width="2" />  
<line x1="226" y1="50" x2="226" y2="94" stroke="currentColor" stroke-width="3" />  
<line x1="319" y1="62" x2="319" y2="82" stroke="currentColor" stroke-width="2" />  
<line x1="412" y1="50" x2="412" y2="94" stroke="currentColor" stroke-width="3" />  
<circle cx="140" cy="72" r="6" fill="currentColor" />  
<circle cx="247" cy="72" r="6" fill="currentColor" />  
<g font-family="sans-serif" font-size="13" fill="currentColor" text-anchor="middle">  
<text x="140" y="38">18 Sep: 2.61</text>  
<text x="255" y="38">14 Sep: 2.81</text>  
<text x="226" y="112">floor 2.77</text>  
<text x="319" y="112">centre 2.95</text>  
<text x="412" y="112">ceiling 3.13</text>  
</g>  
<g font-family="sans-serif" font-size="13" fill="currentColor">  
<text x="30" y="145">← pound weaker</text>  
<text x="450" y="145" text-anchor="end">pound stronger →</text>  
</g>  
</svg>

**Why make such a promise?** Germany was known for low inflation. Tying the pound to the mark was a way to borrow that reputation and anchor expectations. British inflation did fall, from 9.2% in October 1990 to 3.7% in August 1992. That timing alone does not show how much of the fall the peg caused, since other things were not equal: Britain also went through a recession. [econlib](https://www.econlib.org/wednesday-black-and-white/)

**The invariant:** to state any peg exactly, name four things.

| Part | Britain, 1990 to 1992 |
| --- | --- |
| Which price | Marks per pound |
| Central number | 2.95 |
| Allowed room | About 6% each way |
| Who is committed | The authorities, not private traders |

The peg did **not** promise a fixed value against the US dollar, stable shop prices, or that the arrangement would last forever.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the week the promise ended

Between 14 and 18 September 1992, the pound went from DM 2.8131 to DM 2.6100. [ebc](https://www.ebc.com/forex/what-happened-on-black-wednesday-the-day-the-pound-floated)

**1. Read the units.** These are marks per pound, so the number prices one pound. *Why first:* the direction of every later step depends on it.

**2. Name the direction.** The number fell, so the pound depreciated and the mark appreciated.

**3. Size the pound's move.**

$$
\frac{2.6100 - 2.8131}{2.8131} \approx -7.2\%
$$

**4. Size the mark's move.** Flip the quote first. Pounds per mark went from about 0.3555 to 0.3831, a rise of about **7.8%**. *Why it is not 7.2%:* the two percent changes start from different bases.

**5. Find who is affected.** The 29,500-mark car went from about £10,487 to £11,303, so the British buyer lost. A £10 bottle of Scotch went from DM 28.13 to DM 26.10, so it became cheaper for a German buyer, which helps the British seller.

**6. Compare with the promise.** DM 2.61 is below the old floor. By 18 September Britain had already left, so no British promise about that floor was still in force.

#### Faded example: your turn

An imaginary country uses the crown. It pegs at **8.00 crowns per euro**, with a band of **2% each way**. The rate moves to **8.12**.

- Step 1 (done): the number prices one euro, in crowns.
- Step 2 (done): it rose, so the euro appreciated and the crown depreciated.

> [!question] Finish steps 3 to 5  
> 3. By what percent did the euro rise, and by what percent did the crown fall?  
> 4. What happens to the crown cost of a €500 machine?  
> 5. Is the peg still being kept? Which edge of the band is the **weak** edge for the crown?

> [!check]- Answer & Why  
> 3. The euro rose $8.12/8.00 - 1 = 1.5\%$. The crown fell $8.00/8.12 - 1 \approx -1.48\%$, because its own value is the flipped quote.  
> 4. It rises from 4,000 to 4,060 crowns. The buyer needs more crowns for the same euros.  
> 5. Yes. The limits are 7.84 and 8.16, and 8.12 is inside. The weak edge for the crown is **8.16**, the *higher* number, because it means paying more crowns for one euro. In Britain's quote the weak edge was the lower number, because that quote priced the home currency.

#### Misconception repair

**"A rise in yen per dollar means the yen got stronger."**  
This is tempting because "yen" sits next to a rising number. But the number is a price tag on the **dollar**. At 100 yen per dollar, one yen buys $0.0100. At 125, it buys only $0.0080. The dollar rose 25% and the yen fell 20%. When unsure, flip the quote so that your currency is the one being priced.

**"A peg is a legal price that markets cannot challenge."**  
A peg is a commitment about where a market price will stay. Traders can doubt it, and their selling can press the rate against the edge. Keeping the promise then requires action from the authorities, and that action has costs and limits. Black Wednesday shows that a peg can be abandoned. What Britain could do to hold the line, and why it may not be enough, is the subject of the next unit.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> A country's currency sits inside its band. Foreigners suddenly lose interest in buying the country's assets, while residents keep buying just as many imports. Explain what happens to pressure on the exchange rate, and why announcing a peg does not remove that pressure.

> [!check]- Answer & Why  
> Demand for the currency falls because fewer foreigners need it to buy assets. Supply stays high because residents still offer it to pay for imports. At the old rate, more is offered than wanted, so the rate is pushed toward the weak edge of the band.
>
> The announcement states where the authorities intend the rate to be. It does not by itself create a buyer for the extra currency on offer. A believed promise may affect what people choose to do, but if the gap persists, the authorities must act or change the promise.

> [!question] 2. Apply it to a new case  
> A country pegs its currency, the ko, at exactly **4.00 ko per US dollar**. At first one euro costs $1.20. The dollar then strengthens until one euro costs $1.00, and the peg holds.
>
> - Did the ko move against the euro? In which direction, and by what percent?
> - A local firm sells a crate for 480 ko to a European buyer. Is it helped or hurt?

> [!check]- Answer & Why  
> **The ko appreciated against the euro.** At first one euro cost $1.20 \times 4.00 = 4.80$ ko. Later it cost $1.00 \times 4.00 = 4.00$ ko. In euros per ko, the value went from $1/4.80$ to $1/4.00$, so the ko rose **20%**. The euro's price in ko fell about 16.7%.
>
> **The exporter is hurt.** The crate's price for the European buyer rises from €100 to €120, even though the firm changed nothing.
>
> **Why:** a peg fixes the price against the anchor only. When the anchor moves against other currencies, the pegged currency moves with it. "Our exchange rate is fixed" is incomplete until you ask: fixed against what?

---

### Retention Anchors

**Core primitives**

- **Nominal exchange rate:** the quoted price of one currency in units of another.
- **Appreciation / depreciation:** a currency buys more / less of another.
- **Peg:** an official commitment to a number or band against an anchor currency.

**Causal edges**

- More demand for a currency, other things equal → it tends to appreciate.
- More supply of a currency, other things equal → it tends to depreciate.
- Home currency depreciates, price tags unchanged → imports cost more at home, and exports look cheaper abroad.
- Anchor currency moves against a third currency → the pegged currency moves with it.

**Boundary conditions**

- Always check which currency is being priced before saying "up" or "down".
- "Fixed" means fixed against the anchor, not against everything.
- A band permits movement inside its edges.
- A peg is a commitment that can be tested, changed or abandoned.

**One-line answer to the title:** Britain was defending a promise that a pound would stay worth roughly DM 2.95, and no less than about DM 2.77.

## Defending a Line: Reserves, Rates, and Limits

## Defending a Line: Reserves, Rates, and Limits

### Advance Organizer

**Where you are.** You have seen what a peg is (a promise to hold the exchange rate at a chosen level) and what Britain was defending on Black Wednesday in 1992. This unit opens up the machinery of that defense.

**What you already hold**

- A price settles where the amount people want to buy equals the amount they want to sell.
- A central bank steers its policy rate using the rate it pays on bank reserves, the rate at which it lends, and purchases or sales of bonds.
- On 16 September 1992, Britain tried and failed to keep the pound above an agreed minimum value against the German mark.

**The problem solved.** Given a central bank under pressure, you will be able to say what it can spend, what that costs, and whether it can be *forced* to stop.

> [!question] Entry Prediction  
> Bank W is stopping its currency from **falling** and holds 40 billion dollars of foreign currency. Bank S is stopping its currency from **rising** and can create its own money.
>
> Which one can run out of what it needs? Can the other one ever give up? Commit to an answer and a reason.

> [!check]- Answer & Why  
> Bank W can run out, because it pays with dollars and it cannot create dollars.
>
> Bank S cannot run out of its own money, **but it can still give up**. Each defense adds foreign assets to its books, and it may decide that the growing risk is no longer worth it. "Able to continue" and "willing to continue" are different things.

### Concrete-to-Abstract Model

#### The concrete case

On Black Wednesday, more people wanted to sell pounds than buy them at the promised minimum price. The Bank of England bought pounds with its foreign currency. It also raised its policy rate from 10% to 12% and announced a rise to 15%. That evening Britain left the arrangement, and the 15% rate never took effect.

To see why, use a made-up country, **Crownland**. It promises that 1 crown is worth 0.50 dollars (2 crowns per dollar).

#### The picture: a market for crowns

Here the "good" being traded is the crown, and its price is in dollars. At the promised price, people want to **sell 10 billion** crowns a month (to buy imports or move savings abroad) but others want to **buy only 6 billion**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" width="100%" role="img" aria-labelledby="crownTitle" fill="none" stroke="currentColor" font-family="sans-serif" font-size="13">  
<title id="crownTitle">Crown market under a peg (svg_diagram)</title>  
<line x1="80" y1="340" x2="610" y2="340" stroke-width="1.5" />  
<line x1="80" y1="340" x2="80" y2="35" stroke-width="1.5" />  
<line x1="80" y1="150" x2="610" y2="150" stroke-width="2.5" />  
<line x1="180" y1="75" x2="420" y2="323" stroke-width="2" />  
<line x1="200" y1="325" x2="460" y2="56" stroke-width="2" />  
<line x1="400" y1="297" x2="600" y2="90" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="80" y1="210" x2="311" y2="210" stroke-dasharray="3 4" />  
<line x1="253" y1="150" x2="253" y2="340" stroke-dasharray="3 4" />  
<line x1="369" y1="150" x2="369" y2="340" stroke-dasharray="3 4" />  
<line x1="542" y1="150" x2="542" y2="340" stroke-dasharray="3 4" />  
<path d="M253 138 L253 130 L369 130 L369 138" stroke-width="1.5" />  
<g fill="currentColor" stroke="none">  
<text x="80" y="22">Dollars per crown (svg_diagram)</text>  
<text x="88" y="143">Peg: 0.50</text>  
<text x="88" y="228">Price with no help</text>  
<text x="160" y="68">Demand for crowns</text>  
<text x="452" y="48">Supply of crowns</text>  
<text x="548" y="82">Supply later</text>  
<text x="311" y="120" text-anchor="middle">Gap: central bank buys 4 bn</text>  
<text x="253" y="358" text-anchor="middle">6</text>  
<text x="369" y="358" text-anchor="middle">10</text>  
<text x="542" y="358" text-anchor="middle">16</text>  
<text x="345" y="385" text-anchor="middle">Billions of crowns per month</text>  
</g>  
</svg>

Left alone, the price would fall to where the two solid curves cross. To keep it at 0.50, **someone must buy the extra 4 billion crowns**. That someone is the central bank.

#### New idea 1: foreign-exchange intervention

**Foreign-exchange intervention** is a central bank buying or selling its own currency against foreign currency to move or hold the exchange rate.

**The invariant:** at the promised price, any gap between sellers and buyers must be filled from the central bank's balance sheet. If it is not filled, the price moves.

This gap is not simply "the trade deficit." A country can import more than it exports and lose no reserves, if foreigners willingly lend or invest enough to cover the difference. A trade deficit is not by itself an economic loss. The pressure here comes from total sales of crowns exceeding total purchases.

#### New idea 2: defense asymmetry

**Defense asymmetry** means the two directions of defense run into different limits.

|  | Stop a currency **falling** | Stop a currency **rising** |
| --- | --- | --- |
| Central bank buys | Its own currency | Foreign currency |
| Central bank pays with | Foreign reserves | Newly created home money |
| Can it create what it pays with? | No | Yes |
| What builds up | Shrinking reserves | A growing pile of foreign assets |
| How it ends | It may be forced to stop | It chooses whether to stop |

<!-- tapestry-visual:start id=ch06.it02.v1 -->
![Left, foreign money leaves a partly empty vault to buy back home currency. Right, a press issues new francs while foreign money accumulates in a tall stack.](Attachments/ch06_it02_v1.jpg)
*One defense empties a stock the bank cannot refill at will; the other fills a pile the bank may not want to keep enlarging.*
<!-- tapestry-visual:end id=ch06.it02.v1 -->

**Where the picture can mislead:** the press on the right never runs dry, but that does not make the defense free. Watch the **foreign assets pile**. The left vault can also be topped up by borrowing, for example from the International Monetary Fund (IMF), but borrowed reserves must be repaid.

### Worked → Faded Practice + Misconception Repair

#### Worked example: tracing Crownland's defense

Crownland starts with 12 billion dollars of reserves, worth 24 billion crowns at the peg. All balance-sheet figures below are in billions of crowns.

| Central bank balance sheet | Start | After selling 2 bn dollars | After also buying bonds |
| --- | --- | --- | --- |
| **Asset:** foreign reserves | 24 | 20 | 20 |
| **Asset:** home government bonds | 16 | 16 | 20 |
| **Liability:** cash | 22 | 22 | 22 |
| **Liability:** bank reserves | 14 | 10 | 14 |
| **Net worth** | 4 | 4 | 4 |

**Step 1: size the gap.** $10 - 6 = 4$ billion crowns.  
*Why:* only the unmatched sales push the price down.

**Step 2: convert to dollars.** $4 \times 0.50 = 2$ billion dollars a month.  
*Why:* reserves are dollars, so the limit must be measured in dollars.

**Step 3: record both sides.** The bank hands over dollars, so its assets fall. Payment in crowns comes out of commercial banks' accounts at the central bank, so bank reserves fall too.  
*Why:* if a household or firm is the buyer of dollars, its bank deposit also shrinks. Broad money falls.

**Step 4: decide whether to replace the bank reserves.** Fewer reserves push the overnight rate up. To hold the rate steady, the central bank buys 4 billion crowns of bonds.  
*Why:* this restores **bank reserves**, the crown balances banks use to pay each other. It does not restore **foreign reserves**. (Bank reserves are also not a stack of customer deposits waiting to be lent out: banks create deposits when they lend.)

**Step 5: estimate the runway.** $12 \div 2 = 6$ months.

**Step 6: let expectations change.** After two months, 8 billion dollars remain. People now expect the peg to break, so monthly sales jump to 16 billion (the dashed curve). The gap becomes $16 - 6 = 10$ billion crowns, or 5 billion dollars. The runway is now $8 \div 5 = 1.6$ months.  
*Why:* dividing reserves by today's drain assumes people will keep behaving as they do today. They may not.

#### New idea 3: interest-rate defense

An **interest-rate defense** is raising interest rates to make people more willing to hold the currency and less willing to sell it. It costs no reserves directly, but it reaches the whole economy.

```mermaid
flowchart TD
    A["Central bank raises the policy rate"] --> B["Holding crowns pays more"]
    A --> C["Borrowing crowns costs more"]
    B --> D["More demand, fewer sales of crowns"]
    C --> D
    D --> E["Smaller gap, slower reserve loss"]
    C --> F["Households and firms spend less"]
    F --> G["Output falls and unemployment rises"]
    G --> H["Doubt that the bank will keep rates high"]
    H -->|"can reverse the gain"| D
```

The difficulty is scale. A rate of 12% **a year** is only about $12 \div 52 \approx 0.23\%$ **a week**. Someone who fears a 10% fall next week gains far less from the extra interest than they stand to lose.

#### Faded practice: you finish it

Crownland has 8 billion dollars left. It raises its policy rate from 6% to 14%. At the peg, monthly sales of crowns drop from 16 to 13 billion, and purchases rise from 6 to 9 billion.

> [!question] Complete the defense
>
> 1. What is the new gap, in crowns and in dollars?
> 2. How many months of runway are there now?
> 3. Borrowers owe 200 billion crowns on loans whose rate moves fully with the policy rate. How much extra interest do they pay per year?

> [!check]- Answer & Why
>
> 1. $13 - 9 = 4$ billion crowns, which is $4 \times 0.50 = 2$ billion dollars a month.
> 2. $8 \div 2 = 4$ months, up from 1.6. The higher rate **bought time** by shrinking the gap. It did not close the gap.
> 3. The rise is 8 percentage points, so $200 \times 0.08 = 16$ billion crowns a year. That money is no longer available to borrowers for other spending. Lenders receive it, but if borrowers cut spending by more than lenders raise theirs, total demand falls.

#### Misconception repair 1: "A central bank can defend any peg as long as it chooses"

For a falling currency, choice is limited by usable foreign reserves and by how much economic pain high rates can impose. Creating more crowns does not help, since the problem is already too many crowns being offered for sale.

Sri Lanka showed the reserve limit in 2022. It had been holding the rupee near 200 per dollar, ran very short of usable foreign currency, and let go in March. The rupee then fell steeply.

The same limit explains why government debt is not one single thing. A government with its own central bank is not just a large household when it owes its **own** currency. When it owes **dollars**, it is much more constrained, because neither it nor its central bank can create them.

#### Misconception repair 2: "A central bank that can create money will never abandon a cap"

During the euro-area debt crisis, many people wanted the safety of Swiss francs, and the franc rose sharply. That made Swiss goods dearer for foreign buyers and squeezed exporters. It also pushed prices in Switzerland downward.

In September 2011 the Swiss National Bank (SNB) promised that a euro would cost **at least 1.20 francs**. This is a cap on the franc's value: 1 franc could buy at most about 0.83 euros. To enforce it, the SNB stood ready to create francs and buy foreign currency.

Its foreign currency holdings roughly doubled, from about 250 billion francs at the end of 2011 to about 500 billion at the end of 2014.

On **15 January 2015**, the SNB dropped the cap without warning and cut its deposit interest rate to −0.75%, to discourage holding francs. The franc jumped. The SNB had not run out of francs. It judged that the cap was no longer justified, at a time when the euro was weakening and the European Central Bank was expected to loosen policy further. Holding on looked likely to require still larger purchases.

**The risk in one line:** if you buy 100 billion euros at 1.20, you pay 120 billion francs. If a euro later costs 1.00 franc, those euros are worth 100 billion francs, a loss of 20 billion in franc terms. The SNB did report a large loss for the first half of 2015.

Creating money can carry an inflation risk too. That risk was muted in Switzerland then, with inflation near or below zero. A country already fighting high inflation would face a sharper conflict.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the mechanism  
> A central bank raises rates enormously to stop its currency falling. In three or four links, explain how this can help and why it can still fail.

> [!check]- Answer & Why  
> A higher rate rewards holding the currency and raises the cost of borrowing it to sell. That shrinks the gap, so reserves drain more slowly.
>
> The same rate raises borrowing costs across the economy, cutting spending and raising unemployment. If people doubt the bank will tolerate that, they expect the peg to break, and selling resumes. The defense fails if the reward is small next to the feared fall, or if the promise to keep rates high is not believed.

> [!question] 2. New case: falling currency  
> A central bank has 18 billion dollars of reserves. It must set aside 6 billion to repay government dollar debt that lenders will not renew. Its monthly intervention is 1.5 billion dollars. A minister says, "We have 12 months, and we can always print more of our money." Assess both claims.

> [!check]- Answer & Why  
> **Runway:** $(18 - 6) \div 1.5 = 8$ months, not 12, because the 6 billion is already committed. It could be shorter if selling increases.
>
> **Printing:** it creates home currency, not dollars. The extra money may add to sales of the currency and widen the gap.

> [!question] 3. New case: rising currency  
> A central bank creates 500 billion krona to buy dollars at 10 krona per dollar. It later drops its cap, and a dollar costs 8.5 krona. Find the change in the krona value of its dollars. Does this mean it ran out of the ability to defend?

> [!check]- Answer & Why  
> It bought $500 \div 10 = 50$ billion dollars. They are now worth $50 \times 8.5 = 425$ billion krona, a loss of **75 billion krona**, or 15%.
>
> It did not run out of ability: it could still create krona. Stopping is a decision that weighs further purchases, possible losses and inflation risk against the harm a stronger krona does to exporters and to the inflation target.

### Retention Anchors

**Core primitives**

- **Foreign-exchange intervention:** the central bank trades its own currency for foreign currency to fill the gap at a chosen price.
- **Interest-rate defense:** higher rates shrink the selling pressure, at a cost to borrowing, spending and jobs.
- **Defense asymmetry:** you cannot create foreign money; you can create your own.

**Causal edges**

- Weak currency → sell foreign reserves → reserves shrink, and bank reserves shrink unless replaced.
- Higher rate → smaller gap → more time, but weaker economy.
- Strong currency → create home money, buy foreign assets → larger balance sheet and more exposure to losses.

**Boundary conditions**

- "Months of runway" holds only while behavior stays the same.
- Borrowed reserves extend a defense but do not make it unlimited.
- Unlimited **ability** to create money is not an unlimited **commitment** to do so.

**One sentence to keep:** a falling-currency defense can be forced to end, while a rising-currency defense ends when the central bank decides the price of continuing is too high.

## Money Chasing Returns: Interest Parity

## Money Chasing Returns: Interest Parity

### Advance Organizer

**Where you are.** You have seen a government try to hold its currency at a promised value. This unit explains what moves a currency's price when investors are free to shift money between countries.

**What you bring:**

- **Interest and rollover:** a loan repays the amount borrowed plus interest, and a borrower who relies on renewing loans is exposed if lenders stop.
- **Transmission channels:** a policy-rate change reaches spending and prices through borrowing costs, asset prices, bank credit and expectations.
- **Black Wednesday 1992:** Britain was defending a minimum value for the pound, and higher interest rates did not save it.

**The problem solved.** A central bank surprises markets. Which way does the currency move, what does that do to inflation and output, and why might your forecast be wrong?

**Convention for this unit.** The exchange rate $S$ is the **home-currency price of one unit of foreign currency**.

| What happens to $S$ | Meaning |
| --- | --- |
| $S$ falls | Foreign money is cheaper, so the home currency has **appreciated** |
| $S$ rises | Foreign money is dearer, so the home currency has **depreciated** |

> [!question] Entry Prediction  
> A central bank unexpectedly raises its interest rate from 3% to 5%, while the rate abroad stays at 3%. Commit to two answers:
>
> 1. At the announcement, does the home currency strengthen or weaken?
> 2. Over the next year, **starting from its new level**, would you expect it to strengthen or weaken?

> [!check]- Answer & Why  
> In the basic model, it **strengthens at once** and is then **expected to weaken**. Investors rush toward the higher rate, bidding the currency up immediately. It rises until the expected later fall cancels the extra interest. If you predicted continued strengthening, keep that guess in mind as you read.

### Concrete-to-Abstract Model

#### Concrete: the yen, summer 2024

For a long time, borrowing in Japanese yen was very cheap, while US dollar interest rates were above 5%. Many investors borrowed yen, exchanged them for other currencies, and invested at higher returns.

- In early July 2024, one dollar cost about ¥161.
- On 31 July, the Bank of Japan raised its policy rate from a range of 0–0.1% to about 0.25%.
- By 5 August, one dollar cost about ¥142 at the day's low. Japan's main share index fell more than 12% that day.

The rate gap was still about 5 percentage points, yet the dollar had lost about 12% of its yen price in roughly a month. The yen had started rising before the rate decision, helped by official yen buying, and a weak US jobs report added pressure in August. A small rate rise was therefore one trigger among several.

To explain this, start with what an investor compares.

#### Representational: two routes for the same money

You have one unit of home currency to lend for a year.

| Step | Stay home | Go abroad |
| --- | --- | --- |
| Today | Lend 1 at home rate $i$ | Buy $1/S$ units of foreign money |
| During the year | Earn interest | Earn foreign rate $i^*$ |
| In one year | Receive $1+i$ | Convert back at the expected rate $S^e$ |
| Expected result | $1+i$ | $(1+i^*)\dfrac{S^e}{S}$ |

Here $S^e$ is the exchange rate that investors **expect** one year from now.

#### Abstract: the invariant

Suppose money moves freely and cheaply, and investors see both routes as equally risky. If one route offers a higher expected return, money flows into it, changing $S$ until the advantage disappears:

$$
1+i = (1+i^*)\frac{S^e}{S}
$$

This is **uncovered interest parity**. "Uncovered" means you have *not* locked in today the rate at which you will convert back, so you bear the risk that it changes. For small rates, it is approximately:

$$
i \approx i^* + \frac{S^e - S}{S}
$$

In words: **home interest ≈ foreign interest + expected percentage rise in the price of foreign money**. A higher home rate goes with an expected weakening of the home currency.

Solving for today's rate gives the forecasting tool:

$$
S = S^e\,\frac{1+i^*}{1+i}
$$

### Worked -> Faded Practice + Misconception Repair

#### Worked example 1: a surprise rate rise

The home currency is the crown and the foreign currency is the dollar. Initially $i = i^* = 3\%$ and $S^e = 20$ crowns per dollar. The central bank unexpectedly raises $i$ to 5% for the year.

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Before | $S = 20 \times \frac{1.03}{1.03} = 20.00$ | Equal rates, so no expected change is needed |
| 2. Hold fixed | $S^e = 20$, $i^* = 3\%$ | Other things equal isolates the rate surprise |
| 3. After | $S = 20 \times \frac{1.03}{1.05} \approx 19.62$ | Buying of crowns makes each dollar cheaper |
| 4. Immediate move | $\frac{19.62-20}{20} \approx -1.9\%$ | The price of a dollar falls: the crown appreciates |
| 5. Expected path | $\frac{20-19.62}{19.62} \approx +1.9\%$ | The expected weakening offsets the extra 2 points of interest |

**Exchange-rate path after a surprise rate rise (svg_diagram)**

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 260" width="100%" role="img" aria-label="The price of a dollar in crowns drops from 20.00 to 19.62 at the rate surprise, then is expected to climb back to 20.00 over one year.">  
<title>Exchange-rate path after a surprise rate rise (svg_diagram)</title>  
<g stroke="currentColor" fill="none">  
<path d="M70 35 V220 H560" stroke-width="1" />  
<path d="M200 70 H520" stroke-width="1" stroke-dasharray="5 5" />  
<path d="M200 170 V220" stroke-width="1" stroke-dasharray="3 4" />  
<path d="M70 70 H200 V170 L520 70" stroke-width="3" />  
</g>  
<g fill="currentColor" font-size="13" font-family="sans-serif">  
<text x="20" y="22">Crowns per dollar (lower on chart = stronger crown)</text>  
<text x="25" y="74">20.00</text>  
<text x="25" y="174">19.62</text>  
<text x="200" y="240" text-anchor="middle">Rate surprise</text>  
<text x="520" y="240" text-anchor="middle">One year later</text>  
<text x="212" y="194">1. Instant jump: crown strengthens</text>  
<text x="345" y="150">2. Expected drift: crown weakens</text>  
<text x="370" y="60">Expected future rate</text>  
</g>  
</svg>

The size of the jump depends on how long the rate gap is expected to last. A 2-point gap expected for several years moves the currency more than the same gap expected for one.

> [!question] Faded step: a rise that disappoints  
> Keep $S^e = 20$ and $i^* = 3\%$. Before the meeting, markets were confident the rate would rise from 3% to **6%**. The bank raises it to only **5%**.
>
> - Rate just before the announcement: $S = 20 \times \frac{1.03}{1.06} \approx 19.43$
> - Rate just after: $S =$ ______
> - The crown therefore ______ on the announcement, because ______.

> [!check]- Answer & Why  
> After the announcement, $S = 20 \times \frac{1.03}{1.05} \approx 19.62$. The crown **weakens** by about 1%, even though its interest rate rose. The expected 6% was already built into the price before the meeting. Only the difference from expectations is news.

#### The exchange-rate channel

The **exchange-rate channel** is the route by which a policy rate affects inflation and output through the currency. It adds to the channels you already know.

```mermaid
flowchart LR
    R["Surprise rate rise"] --> E["Home currency appreciates"]
    E --> M["Imports cheaper in home money"]
    E --> X["Exports dearer to foreigners"]
    M --> P["Lower inflation"]
    M --> N["Net exports fall"]
    X --> N
    N --> D["Demand and output fall"]
    D --> P
```

**The trade-off:** cheaper imports help reduce inflation, but exporters and home firms competing with imports lose sales.

**The timing:** recall the long lags of policy. The currency can move in seconds, while trade volumes and shop prices adjust over months or longer.

#### Misconception repair 1: "Raising rates guarantees a stronger currency"

The prediction above held $S^e$ and $i^*$ fixed. Real events need not.

| What goes wrong | Mechanism |
| --- | --- |
| The rise was expected, or too small | Today's price already reflected it |
| The foreign rate also rises | The home advantage shrinks or vanishes |
| $S^e$ rises | Investors now expect a weaker home currency in future |
| Investors see more risk | They demand extra return to hold the currency |

For example, suppose the rate rises to 5%, but alarmed investors now expect $S^e = 21$:

$$
S = 21 \times \frac{1.03}{1.05} = 20.60
$$

The price of a dollar **rises** from 20 to 20.60, so the crown weakens despite the rate rise.

Real interest rates matter here too. A 5% rate with 8% expected inflation is a real rate of about −3%. That can be a loose stance, and investors may expect the currency to keep losing value.

On Black Wednesday, Britain raised its lending rate from 10% to 12% and announced a further rise to 15%. Investors doubted that such rates could last in a weak economy, and the pound still broke through its floor.

#### Worked example 2: the carry trade

A **carry trade** means borrowing in a low-interest currency to lend in a high-interest one, without locking in the rate for converting back.

With illustrative numbers, you borrow ¥1,000,000 at 0.5%. The lender requires ¥100,000 of your own money as a safety cushion. At ¥150 per dollar, you buy $6,666.67 and lend it at 5%.

| After one year | If a dollar still costs ¥150 | Why |
| --- | --- | --- |
| Dollars received | $7,000 | Principal plus 5% |
| Converted to yen | ¥1,050,000 | $7,000 × 150 |
| Loan repayment | ¥1,005,000 | Principal plus 0.5% |
| Gain | ¥45,000 | 45% of your ¥100,000 cushion |

The break-even rate is $1{,}005{,}000 / 7{,}000 \approx 143.57$. If a dollar ends the year below about ¥143.57, you lose money.

> [!question] Faded step: the yen strengthens  
> A dollar costs ¥138 at the end of the year. Find the yen received, the gain or loss after repayment, and that result as a share of your ¥100,000.

> [!check]- Answer & Why  
> You receive $7,000 × 138 = ¥966,000. After repaying ¥1,005,000, you **lose ¥39,000**, or 39% of your own money. An 8% fall in the dollar outweighed the 4.5-point interest gap. Borrowing made the loss large relative to your stake.

#### Misconception repair 2: "A higher foreign rate is free profit"

Parity says the high-rate currency should weaken enough to cancel the interest advantage. In actual data, it often has not done so over short periods, so carry trades can earn money for long stretches. One leading explanation is that these gains are partly payment for the risk of sudden, large losses.

Those losses can feed themselves:

```mermaid
flowchart TD
    A["Trigger: borrowed currency starts rising"] --> B["Carry traders lose money"]
    B --> C["Lenders demand bigger cushions"]
    C --> D["Traders sell investments"]
    D --> F["Traders buy borrowed currency to repay"]
    F --> G["Borrowed currency rises further"]
    G --> B
```

This is called an **unwind**: many traders close the same bet at once. It helps explain the 2024 episode, where a move from ¥161 to ¥142 was far larger than a year's interest advantage. It can also turn inflows that financed a country's current-account deficit into a sudden stop.

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> In two or three sentences, explain how a surprise rate rise can make a currency appreciate today **and** be expected to depreciate afterward. State what you are holding fixed.

> [!check]- Answer & Why  
> Hold the foreign rate and the expected future exchange rate fixed. The higher home return attracts buyers, so the currency appreciates immediately. It is then expected to fall back toward the unchanged future value, and that expected fall offsets the extra interest. The two movements cover different times: a jump now, then a path from the new level.

> [!question] Transfer to a new decision  
> A country's rate is 9% and the foreign rate is 4%. Its current-account deficit is financed largely by short-term carry money. Inflation has been falling, and the central bank unexpectedly cuts to 7% when no change was expected. The expected rate in one year stays at 50 home units per dollar.
>
> 1. Calculate today's exchange rate before and after.
> 2. Trace the likely effect on inflation and output.
> 3. Name one balance-of-payments danger and one reason the move could be larger than you calculated.

> [!check]- Answer & Why
>
> 1. Before: $50 \times 1.04/1.09 \approx 47.71$. After: $50 \times 1.04/1.07 \approx 48.60$. The price of a dollar rises about 1.9%, so the home currency depreciates. This assumes the new rate gap applies for the year.
> 2. Imports become dearer, adding to inflation. Exports become cheaper to foreigners, which tends to raise net exports and output. Lower borrowing costs also support spending. The central bank gains demand support but risks slowing or reversing the fall in inflation.
> 3. The deficit needs continuing finance. If carry money leaves, the country must attract other funds, sell assets, use reserves or cut the deficit. The currency could fall much further if losses start an unwind, or if investors revise $S^e$ upward because they doubt the bank's commitment to low inflation.

### Retention Anchors

**Core primitives**

- **Uncovered interest parity:** $1+i = (1+i^*)S^e/S$. Expected returns are equal when measured in the same currency.
- **Carry trade:** borrow low, lend high, and bear the exchange-rate risk.
- **Exchange-rate channel:** policy rate → currency → import prices and net exports → inflation and output.

**Causal edges, other things equal**

- Home rate higher than expected → immediate appreciation → expected depreciation from the new level.
- Expected future currency weakness → depreciation today.
- Losses on borrowed bets → forced closing → further losses for those still in the trade.

**Boundary conditions**

- Parity is a benchmark, not a reliable short-run forecast.
- It assumes free and cheap movement of money, and no extra reward for bearing risk.
- A rate announcement is news only relative to what markets expected.
- A rate gap is income you may earn. The exchange rate can take back more than all of it.

## Real Exchange Rates and Pass-Through

## Real Exchange Rates and Pass-Through

### Advance Organizer

You already know that a **nominal exchange rate** is the price of one money in terms of another, and that a **depreciation** means your money buys less foreign money. This unit asks what that fall actually does:

1. Do the country's goods become cheaper compared with foreign goods?
2. How much of the fall reaches shop prices and inflation?
3. When does the trade balance respond, and in which direction?

Three refreshers:

- **The CPI (2021–22 inflation):** the consumer price index tracks the cost of a weighted basket of what households buy.
- **Australia and Greece:** a deficit has to be financed by borrowing or selling assets, so what matters includes whether that funding can continue.
- **Black Wednesday 1992:** Britain was defending a minimum value for the pound inside Europe's Exchange Rate Mechanism (a system that kept member currencies within set bands), gave up, and the pound fell.

**Convention used throughout:** $e$ is the number of units of *home* currency needed to buy *one unit of foreign* currency. **A rise in $e$ is a home depreciation.** Some sources quote rates the other way round, so check before calculating.

> [!question] Entry Prediction  
> Over one year, the price of foreign money rises 25%. Home prices rise 20%, and foreign prices do not change.
>
> 1. Compared with home goods, how much dearer have foreign goods become: about 25%, 4%, or 45%?
> 2. In the first few months after a sudden depreciation, is the trade deficit more likely to shrink or widen?

> [!check]- Answer & Why
>
> 1. **About 4%.** Foreign goods cost 1.25 times as much in home money, but home goods also cost 1.20 times as much, and $1.25 / 1.20 \approx 1.04$. Home inflation used up most of the currency's fall.
> 2. **Often widen.** The bill for imports can rise at once, while the quantities people buy and sell change slowly.

### Concrete-to-Abstract Model

#### Case 1: Turkey 2022, when a falling currency was not enough

The Turkish lira lost about another 30% of its value against the dollar in 2022, ending near 18.7 per dollar, from about 13.3 a year earlier. Official annual inflation in December was 64.27%. US inflation was about 6.5%. [finance.yahoo.com](https://sg.finance.yahoo.com/news/turkeys-inflation-drops-64-27-100413106.html)[dailysabah](https://www.dailysabah.com/business/economy/turkiye-touts-downward-trend-as-inflation-falls-sharply-to-around-64/amp)

Did Turkish goods become cheaper than American goods? Picture one basket in each country, and assume for illustration that both cost the same at the start.

|  | End-2021 | End-2022 |
| --- | --- | --- |
| Lira per dollar ($e$) | 13.3 | 18.7 |
| US basket in dollars ($P^*$) | $10.00 | $10.65 |
| US basket in lira ($e \times P^*$) | 133 | 199 |
| Turkish basket in lira ($P$) | 133 | 218 |
| **US basket ÷ Turkish basket** | **1.00** | **0.91** |

The American basket now costs about **9% less** than the Turkish one. The lira fell sharply in money markets, yet Turkish goods became *relatively dearer*, because Turkish prices rose faster than the exchange rate moved. (This covers one year and one trading partner, using official data that some independent economists argued understated inflation.)

#### Name it: the real exchange rate

The last row of the table is the **real exchange rate**: the price of the foreign basket measured in home baskets.

$$
q = \frac{e \times P^*}{P}
$$

Here $P$ is the home price level and $P^*$ is the foreign price level.

- **$q$ rises** (real depreciation): home goods become relatively cheaper, a gain in **price competitiveness**.
- **$q$ falls** (real appreciation): home goods become relatively dearer.

For changes over time:

$$
\frac{q_1}{q_0} = \frac{e_1}{e_0} \times \frac{1+\pi^*}{1+\pi}
$$

where $\pi$ and $\pi^*$ are home and foreign inflation over the same period.

This is the same move you made in *What Money Buys*: strip price changes out of a money figure to find the real one. Because price *indexes* depend on their base year, a $q$ built from them tells you about **changes**, not whether a country is cheap in absolute terms.

Two traps:

- **The shortcut breaks when changes are large.** "Change in $e$ + foreign inflation − home inflation" works for small numbers. For Turkey it gives about −17%, while the exact answer is about −9%.
- **Falls and rises are not symmetric.** The lira lost about 29% of its dollar value, but the lira price of a dollar rose about 41%. The formula needs the second number.

#### Case 2: Britain after 2016, how far the fall travels

Sterling dropped sharply around the 2016 referendum on leaving the European Union. CPI inflation, which had been close to zero during 2015, reached 3.1% in November 2017. [ons](https://www.ons.gov.uk/economy/nationalaccounts/uksectoraccounts/compendium/economicreview/july2019/exchangeratepassthroughandtransmissiontoconsumerpricesfollowingthe2015to2016depreciationofsterling)

The Bank of England's May 2018 review traced the path:

- Sterling was still around 15% below its late-2015 peak against other currencies. [bankofengland](https://www.bankofengland.co.uk/inflation-report/2018/may-2018/costs-and-prices)
- Prices of imports other than energy rose about 10% between late 2015 and late 2017, only around half the rise in foreign export prices once converted into sterling. [bankofengland](https://www.bankofengland.co.uk/inflation-report/2018/may-2018/costs-and-prices)
- Bank staff estimated that consumer prices tend to rise by around 30% of any rise in import prices. [bankofengland](https://www.bankofengland.co.uk/inflation-report/2018/may-2018/costs-and-prices)

**Exchange-rate pass-through** is the share of an exchange-rate change that shows up in prices. It happens in two stages:

$$
\text{CPI effect} \approx \%\Delta e \times \underbrace{s_1}_{\text{share reaching import prices}} \times \underbrace{s_2}_{\text{CPI response to import prices}}
$$

Why is it usually less than complete?

- Foreign sellers may accept a smaller **profit margin** (the gap between price and cost) to keep customers.
- Prices fixed in contracts or price lists change only when renewed.
- A shop price also covers local rent, wages and transport, which do not move directly with $e$.
- Strong competition or weak spending makes price rises harder to impose.

Pass-through is therefore not a fixed constant. Bank of England researchers argue that it depends partly on what caused the currency to move. [conference.nber.org](https://conference.nber.org/conf_papers/f88693/f88693.pdf)

**Level versus rate:** a one-time depreciation pushes the price *level* up. Inflation is higher while that push works through, then falls back, **unless** wages and expectations respond (second-round effects). As with the 1970s oil shocks, this is a cost-push impulse: inflation rises while households' real spending power is squeezed. A central bank can look through it more safely when expectations stay anchored.

#### Case 3: The United States after 1985, when the deficit got worse first

The dollar peaked in early 1985 and by early 1988 had dropped more than 50%. Yet the current account deficit (trade plus income flows) grew from $122.3 billion in 1985 to $162.3 billion in 1987, and only after 1987 did it shrink. [fraser.stlouisfed.org](https://fraser.stlouisfed.org/files/docs/historical/frbchi/fedletter/frbchi_fedletter_1988_007.pdf)[brookings](https://www.brookings.edu/wp-content/uploads/1990/06/1990b_bpea_lawrence_hooper.pdf)

The **J-curve** is this time path: after a depreciation, the trade balance may first worsen and later improve. The balance in home money is

$$
\text{Balance} = (\text{export price} \times \text{export quantity}) - (\text{import price} \times \text{import quantity})
$$

**Import prices can move quickly. Quantities move slowly**, because buyers have existing orders, habits and suppliers.

Take exports of 80 and imports of 100, a balance of −20. Import prices jump 20%, while export prices in home money stay fixed.

- At first, quantities are unchanged: $80 - 120 = -40$.
- Later, export quantity rises 20% and import quantity falls 15%: $96 - 102 = -6$.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 230" width="100%" role="img" style="max-width:520px">  
<title>J-curve after a depreciation (svg_diagram)</title>  
<line x1="60" y1="20" x2="60" y2="195" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="40" x2="490" y2="40" stroke="currentColor" stroke-width="1" />  
<line x1="60" y1="100" x2="490" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="4 4" opacity="0.5" />  
<line x1="130" y1="30" x2="130" y2="195" stroke="currentColor" stroke-width="1" stroke-dasharray="2 3" opacity="0.6" />  
<path d="M60,100 L130,100 C145,160 160,160 200,160 C280,160 320,60 480,58" fill="none" stroke="currentColor" stroke-width="3" />  
<text x="50" y="44" text-anchor="end" font-size="12" fill="currentColor">0</text>  
<text x="50" y="104" text-anchor="end" font-size="12" fill="currentColor">−20</text>  
<text x="50" y="164" text-anchor="end" font-size="12" fill="currentColor">−40</text>  
<text x="134" y="25" font-size="12" fill="currentColor">depreciation</text>  
<text x="200" y="180" text-anchor="middle" font-size="12" fill="currentColor">prices up, quantities unchanged</text>  
<text x="480" y="76" text-anchor="end" font-size="12" fill="currentColor">quantities adjusted: −6</text>  
<text x="300" y="215" text-anchor="middle" font-size="12" fill="currentColor">Time (not to scale) → · Vertical: trade balance (svg_diagram)</text>  
</svg>

The upturn is **not guaranteed**. Quantities must eventually respond strongly enough to outweigh the higher price of each import. Real episodes also mix in other forces: economists studying the US case noted that the dollar had risen sharply just before falling, so trade was still adjusting to the earlier rise. [brookings](https://www.brookings.edu/wp-content/uploads/1987/01/1987a_bpea_krugman_baldwin_bosworth_hooper.pdf)

#### The structure in one picture

```mermaid
flowchart TD
    A["Home currency depreciates: e rises"] --> B["Import prices in home money rise"]
    A --> Q["Real exchange rate q"]
    B --> C["Consumer price level P rises"]
    C -->|"higher P pulls q back down"| Q
    C --> W["Wage demands and expected inflation"]
    W -->|"second-round effects"| C
    B --> N["Near term: larger import bill, trade balance can worsen"]
    Q -->|"slowly"| V["Export quantity up, import quantity down"]
    V --> L["Later: trade balance can improve"]
```

**Invariant:** a nominal move becomes a *lasting* competitiveness gain only to the extent that home prices do not catch up, and it improves the trade balance only once quantities respond enough.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Given:** $e$ rises from 50 to 60. Home inflation is 8% and foreign inflation 2%. In year one, $s_1 = 0.6$ and $s_2 = 0.3$. Exports are 200 and imports 250 (billions, home currency).

| Step | Calculation | Why |
| --- | --- | --- |
| 1. Nominal move | $60/50 - 1 = 20\%$ | Measures the rise in the price of foreign money |
| 2. Real move | $1.20 \times 1.02 / 1.08 = 1.133$ | Removes the price changes; real depreciation is 13.3% |
| 3. Import prices | $0.6 \times 20\% = 12\%$ | Sellers have passed on only part so far |
| 4. CPI effect | $0.3 \times 12\% = 3.6\%$ | Imports are only part of what consumers pay for |
| 5. Starting balance | $200 - 250 = -50$ | Baseline for comparison |
| 6. Near term | $200 - (250 \times 1.12) = -80$ | Price has changed, quantity has not |
| 7. Later: export quantity +10%, import quantity −10% | $220 - 252 = -32$ | Quantity response now outweighs the price rise |

Steps 6 and 7 hold export prices fixed to isolate the exchange-rate effect.

**Policy reading:** the 3.6% price push is already *inside* the 8% inflation figure, so do not add it again. If wage deals and expected inflation stay steady, the central bank has a case for looking through it. If they climb, it has a case for raising the policy rate, at some cost to output.

#### Faded example

> [!question] Your turn  
> $e$ rises from 4.0 to 5.0. Home inflation is 12%, foreign inflation 3%, $s_1 = 0.8$, $s_2 = 0.25$. Exports are 90, imports 120. Later, export quantity rises 8% and import quantity falls 5%. Hold export prices fixed.
>
> **Step 1 is done:** the nominal move is $5/4 - 1 = 25\%$.
>
> Find (a) the real exchange-rate change, (b) the import price and CPI effects, and (c) the balance at the start, near term and later. Has the J turned up past its starting point?

> [!check]- Answer & Why  
> **(a)** $1.25 \times 1.03 / 1.12 \approx 1.15$, a real depreciation of about 15%. Inflation removed part of the 25% nominal move.
>
> **(b)** Import prices rise $0.8 \times 25\% = 20\%$. The CPI effect is $0.25 \times 20\% = 5\%$.
>
> **(c)** Start: $90 - 120 = -30$. Near term: $90 - 144 = -54$. Later: $97.2 - 136.8 = -39.6$.
>
> **Not yet.** The balance has recovered from −54 but is still worse than −30. Quantities moved in the helpful direction, but not far enough to offset a 20% higher import price.

#### Misconception repair

**"A depreciation improves the trade balance immediately."**  
It confuses *price* with *quantity*. Right after the fall, a country may buy nearly the same imports at a higher home-currency price. Improvement needs time and a large enough response, as the faded example shows.

A wider deficit on this downward leg is also not, by itself, a measure of the economy's total loss. It records a gap that must be financed. The real pressures to examine are households' reduced purchasing power and whether the financing will continue.

**"A 20% depreciation means a 20% competitiveness gain."**  
The two match only if home and foreign price levels stay unchanged, or rise in the same proportion. Home inflation, including inflation caused by the depreciation itself, can shrink the gain. In Turkey's 2022 figures it more than cancelled the year's nominal fall.

### Exit Check (Production & Transfer)

> [!question] Explain the mechanism  
> In three or four sentences, explain how one depreciation can worsen the trade balance this quarter and improve it two years later. Then say what could stop the improvement.

> [!check]- Answer & Why  
> A strong answer links these points:
>
> - Import prices in home money rise fairly quickly.
> - Quantities are slow to change because of orders, habits and supplier relationships, so the import bill rises first.
> - Later, buyers cut import quantities and foreigners buy more exports, which can outweigh the higher price.
> - The improvement can fail if quantities respond weakly, home inflation erodes the real depreciation, or other forces (such as booming home spending or a recession abroad) push the balance the other way.
>
> **Why it matters:** "prices fast, quantities slow" explains the dip, while "quantities respond and $P$ does not catch up" is what the recovery needs.

> [!question] New case: judge two claims  
> In one year the price of foreign money rises 30%. Home inflation is 35% and foreign inflation 5%. The country runs a trade deficit, has few foreign-exchange reserves, and unions are seeking 35% pay rises.
>
> - **Minister:** "Exporters just gained a 30% price advantage, so the deficit will close this quarter."
> - **Central bank official:** "This is a one-time price jump, so we need not act."
>
> Evaluate both, and identify the balance-of-payments constraint.

> [!check]- Answer & Why  
> **Minister: wrong on both counts.** $1.30 \times 1.05 / 1.35 \approx 1.01$, so the real depreciation over the year is only about 1%. Even a large real gain would not close the deficit reliably within a quarter, because quantities lag.
>
> **Official: too confident.** A one-time depreciation *can* be looked through, but pay claims near current inflation signal possible second-round effects and unanchored expectations. Those could turn a price-level jump into persistent inflation and further real appreciation if $e$ stops rising. Raising the policy rate could restrain this and support the currency, at the cost of weaker spending and employment.
>
> **Constraint:** the deficit must be financed by foreign borrowing, asset sales or reserve use. With few reserves, a sudden stop in foreign funding could force imports and spending down abruptly. The balance might then "improve" through a recession, which is very different from a healthy rise in exports.
>
> **What you would still want to know:** how much of the 35% came from the depreciation, what expected inflation is doing, and how foreign debt and funding are structured.

### Retention Anchors

**Core primitives**

- **Real exchange rate:** $q = eP^*/P$. Up means home goods are relatively cheaper.
- **Exchange-rate pass-through:** the share of a currency move that reaches import prices, then consumer prices.
- **J-curve:** the trade balance can fall before it rises after a depreciation.

**Causal edges**

- $e$ up → import prices up → CPI up → part of the real depreciation is eroded.
- Prices fast, quantities slow → the near-term balance can worsen.
- Second-round effects → a one-time price push can become persistent inflation.

**Boundary conditions**

- Pass-through varies across countries, periods and causes of the currency move.
- The J-curve is a possibility, not a law.
- Use the exact ratio formula when inflation or currency moves are large.
- Check which way the exchange rate is quoted. Some published real exchange-rate indexes treat a *rise* as an appreciation.

**Three questions for any currency headline:** How much did prices move at home and abroad? How much has passed through so far? Have quantities had time to respond?

## Float, Peg, or Union: The Impossible Trinity

## Float, Peg, or Union: The Impossible Trinity

### Advance Organizer

In **ch06.it02** you saw that a central bank can defend a fixed exchange rate by selling foreign reserves or raising interest rates, and that both have limits. In **ch06.it03** you saw that money moves toward the higher expected return, which links interest rates across countries.

This unit joins those two ideas into one rule. It answers a practical question: **when a shock hits, what can this central bank still do?**

Three terms to learn before we start:

- **Capital flows:** money crossing borders to lend, deposit, or buy assets such as bonds and shares.
- **Independent monetary policy:** the central bank can set its policy interest rate to suit conditions *at home*.
- **Exchange-rate regime:** the standing rule a country follows for the price of its currency in other currencies.

---

> [!question] Entry Prediction  
> Hong Kong fixes its dollar to the US dollar, and money moves in and out freely. In 2022 Hong Kong's economy was shrinking and inflation was low, about 2%. The US central bank was raising interest rates sharply to fight its own inflation.
>
> What happened to Hong Kong's interest rates: **down** to help the economy, **unchanged**, or **up** with the US? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **Up.** The Hong Kong Monetary Authority's (HKMA) rate for lending to banks went from 0.50% to 4.75% during 2022.
>
> Home conditions called for lower rates. But Hong Kong had promised a fixed exchange rate and allowed free movement of money, so its interest rate had to stay near the US rate. The worked example below shows the chain.

---

### Intuition to Formalism

#### Concrete: Britain, 1992

In 1992 Britain was in the European Exchange Rate Mechanism, an arrangement that held the pound within a narrow range against other European currencies. In practice, Germany's currency, the mark, was the anchor. Money could move freely.

- **Germany** had high inflation pressure and kept interest rates high.
- **Britain** was weak after a recession and wanted lower rates.

If British rates fell well below German rates, money would leave pounds for marks, and the pound would drop out of its range. Traders came to doubt that Britain would keep rates painfully high, and sold pounds heavily.

On 16 September 1992 the Bank of England spent reserves buying pounds, raised its rate from 10% to 12%, and announced a further rise to 15%. That evening Britain left the arrangement. The 15% never took effect. The pound fell, and by early 1993 the policy rate was 6%.

Britain wanted three things and could keep only two. It gave up the fixed rate and got back control of its interest rate.

#### Representational: the triangle

In the picture below, each **corner** is something a country would like to have. Each **side** joins two corners: a regime on that side keeps those two and gives up the **opposite** corner.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![Triangle with corners Fixed exchange rate, Free capital movement, and Independent monetary policy. The side labeled Peg or union joins the fixed rate and free capital movement. The side labeled Float joins free capital movement and independent monetary policy. The side labeled Capital controls joins the fixed rate and independent monetary policy.](Attachments/ch06_it05_v1.jpg)
*Pick a side: you keep its two corners and give up the opposite one.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

| Side | Keeps | Gives up | Episode |
| --- | --- | --- | --- |
| **Peg or union** | Fixed rate + free capital | Own interest rate | Hong Kong 2022 |
| **Float** | Free capital + own rate | Fixed rate | Britain after September 1992 |
| **Capital controls** | Fixed rate + own rate | Free capital | China, 1997–2005 |

**Capital controls** are legal limits or taxes on moving money across borders. Examples include caps on how much residents may send abroad, or approval requirements for foreigners buying local assets.

#### Abstract: the invariant rule

The **impossible trinity** says that a country cannot fully have all three of these at once: a fixed exchange rate, free capital movement, and independent monetary policy.

The reason comes from interest parity:

$$
i_{\text{home}} \approx i_{\text{foreign}} + \text{expected depreciation of the home currency}
$$

If capital is free **and** people believe the peg, expected depreciation is about zero. Therefore:

$$
i_{\text{home}} \approx i_{\text{foreign}}
$$

The foreign country whose currency you peg to now effectively sets your interest rate.

---

### First-Principles Mechanism & Misconceptions

#### Worked example: Hong Kong, 2022

The HKMA holds the exchange rate between **7.75 and 7.85 Hong Kong dollars (HK$) per US dollar (US$)**. A *higher* number means a *weaker* HK$. The interest rates and loan below are simplified to show the logic.

**Step 1: A gap opens.** Suppose US rates are 4% and Hong Kong market rates are still 1%.  
*Why it matters:* two currencies with a nearly fixed price now pay very different returns.

**Step 2: Carry trade.** A trader borrows HK$7.8 million at 1\%, converts it at 7.80 into US$1 million, and earns 4% for a year.

- Interest earned: US$40,000
- Interest owed: HK$78,000, which is US$10,000
- Gain if the exchange rate is unchanged: **US$30,000**

*Why it matters:* the peg makes the gain look nearly safe, so many people do this.

**Step 3: The HK$ weakens to the edge.** All those traders are selling HK$. The price reaches 7.85.  
*Why it matters:* the promise now requires the HKMA to act.

**Step 4: The HKMA buys HK$ with US$.** Its foreign reserves fall. Banks pay for this exchange with their balances at the HKMA, so **central-bank reserves in the banking system shrink**. These balances fell by more than half over 2022.  
*Why it matters:* defending the currency automatically drains the money banks use to pay each other.

**Step 5: Interest rates rise.** With reserves scarcer, banks pay more to borrow them overnight. The gap with US rates narrows, and the carry trade loses its appeal.

```mermaid
flowchart TD
  A["US policy rate rises"] --> B["US returns exceed Hong Kong returns"]
  B --> C["Traders sell HK dollars for US dollars"]
  C --> D["HK dollar reaches weak edge of band"]
  D --> E["HKMA buys HK dollars with US reserves"]
  E --> F["Bank reserves in Hong Kong shrink"]
  F --> G["Hong Kong overnight rate rises toward US rate"]
  G --> H["Borrowing costs rise in a weak economy"]
  G -.->|"gap closes, pressure eases"| C
```

**Spiral link (ch04.it02):** there, the central bank steered the overnight rate using its deposit floor, lending ceiling, and open market operations. Under a peg with free capital, those tools still exist, but they must be set to protect the exchange rate. The currency market, through Step 4, moves the quantity of reserves.

#### Faded example: pressure in the other direction

Denmark holds its krone close to a fixed rate against the euro, with free capital movement. In early 2015, money poured **into** kroner.

- **Step 1 (given):** High demand for kroner pushes the krone to *strengthen*.
- **Step 2 (given):** The central bank must supply more kroner.

> [!question] Complete Steps 3–5  
> 3. What does the central bank buy, and what happens to its foreign reserves?  
> 4. What happens to reserves held by Danish banks?  
> 5. Which way must the policy rate go?

> [!check]- Answer & Why  
> 3. It **buys foreign currency** with newly created kroner, so foreign reserves **rise**.  
> 4. Banks' central-bank reserves **rise**, because that is how the new kroner are paid.  
> 5. **Down**, to make holding kroner less attractive. Denmark cut one key rate to **−0.75%**, meaning banks paid to park money there.
>
> **Why this side is easier:** a central bank can create its own currency to sell, but it cannot create foreign currency. The price is the same, though: the peg decides the interest rate, whether or not that rate suits the economy.

#### Two misconceptions: Predict, Refute, Repair

> [!question] Predict: Claim 1  
> "A central bank with large reserves can fix its currency, allow free capital movement, *and* keep its interest rate well below the anchor country's rate." True or false? Why?

> [!check]- Answer & Why  
> **False as a lasting policy.**
>
> **Refute:** the lower rate gives people a reason to sell the home currency for as long as the gap lasts. Each defense uses reserves and drains bank reserves, which pushes the rate back up. If the central bank puts those bank reserves back with open market operations, the gap stays open and foreign reserves keep leaving.
>
> **Repair:** large reserves buy **time**. They do not remove the constraint. Eventually the country must let the rate rise, change the exchange rate, or restrict capital.

> [!question] Predict: Claim 2  
> "A country with a floating currency is shielded from foreign shocks." In 2022 the US raised rates while Japan kept its rates very low and let the yen move. What do you expect happened in Japan?

> [!check]- Answer & Why  
> **Refute:** the yen fell from about 115 per US dollar early in 2022 to about 150 in October. An import priced at US$100 went from ¥11,500 to ¥15,000, about **30% more** if the dollar price was unchanged. Inflation rose to about 4% by December, partly through costlier imports, with energy prices also playing a part. Japan also spent reserves to slow the fall.
>
> **Repair:** floating lets a country **choose** its response. It does not stop the shock from arriving. Here it arrived through the exchange rate and import prices. A recession abroad would also still cut demand for the country's exports.

#### Where the triangle needs care

- **The corners come in degrees.** A country can allow some exchange-rate movement, restrict some flows, and keep some control of its rate.
- **A doubted peg costs extra.** If people see a 1-in-10 chance of a 20% fall within a year, expected depreciation is about 2%. The home rate then needs to be about 2 percentage points *above* the foreign rate.
- **Parity is approximate.** Investors may also demand extra return for risk, and some assets are hard to move across borders.
- **Controls leak and have costs.** People find ways around them, and foreign investors may stay away.
- **A peg does not remove every tool.** The government budget can still be used to cool or support demand.
- **Debated:** the economist Hélène Rey has argued that with free capital movement, even floating countries are pulled strongly by US financial conditions. On this view, floating gives less independence than the triangle suggests.

---

### Contrasting Cases

The **exchange-rate regime spectrum** runs from no national currency to a freely moving one. The middle column assumes capital moves freely.

| Regime | Room for own interest rate | Meaning |
| --- | --- | --- |
| **Currency union** | None | Members share one currency and one central bank |
| **Hard peg** | Almost none | A fixed rate with a very strong commitment |
| **Adjustable peg or band** | Small | A target that can move, or a range |
| **Managed float** | Considerable | The market sets the price, with some intervention |
| **Free float** | Most | The market sets the price |

Now compare episodes:

| Case | What happened | What it shows |
| --- | --- | --- |
| **Hong Kong 2022** | Rates rose with US rates despite a weak economy | Peg + free capital: no own rate |
| **Spain, mid-2000s** | One euro-area rate was low for a booming economy | Union: no national rate at all |
| **China 1997–2005** | About 8.28 yuan per US dollar, with capital controls | Controls create room for both a peg and an own rate |
| **Malaysia 1998** | During a regional crisis: restricted money leaving, pegged at 3.80, then cut rates | Switching sides by giving up free capital. How much it helped is debated |
| **Non-example: Canada 2022** | Raised its rate from 0.25% to 4.25% as US rates also rose | Similar movement, but **chosen**. Its currency floated |

The euro area shows that you must ask **"fixed against whom?"** Spain has a fixed relationship with France because they share a currency. The euro itself floats against the US dollar, so the European Central Bank can set its own rate.

> [!question] Quick discrimination  
> Hong Kong and Canada both raised rates sharply in 2022. What single test tells you whether a country was *forced* to follow?

> [!check]- Answer & Why  
> Ask: **if it had not followed, what was it committed to do?**
>
> Canada could have kept rates lower and accepted a weaker currency. Hong Kong had promised to stop its currency passing 7.85, and that defense would have drained bank reserves and raised rates anyway. Two similar rate paths can come from different constraints.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A pegged country with free capital sets its rate **below** the anchor country's rate. Trace the chain that follows.

> [!check]- Answer & Why  
> Money seeks the higher foreign return → people sell home currency → it weakens toward its limit → the central bank buys it with foreign reserves → foreign reserves fall and bank reserves shrink → the home overnight rate rises.
>
> **Why:** the lower rate and the fixed price together create a gain from moving money out. The pressure lasts until the gap closes or one of the three corners is given up.

> [!question] 2. Discrimination  
> Which corner does each country give up?
>
> - **A:** shares a currency with its neighbours; money moves freely.
> - **B:** sets rates for home inflation; money moves freely.
> - **C:** holds a fixed rate and sets rates for home needs.

> [!check]- Answer & Why
>
> - **A: independent monetary policy.** The shared central bank sets one rate for all members.
> - **B: a fixed exchange rate.** Its rate can differ from foreign rates because the currency is free to adjust.
> - **C: free capital movement.** Limits on flows stop money from moving enough to break the peg or force the rate.

> [!question] 3. Novel transfer  
> Veltria (invented) pegs its crown to the US dollar, with free capital movement. A drought pushes Veltria's inflation to 9%. At the same time, the US is **cutting** rates.
>
> Veltria's central bank wants to raise its rate. What happens if it does so and keeps everything else? What are its options, and what does each cost?

> [!check]- Answer & Why  
> **If it just raises the rate:** money flows in → the crown faces pressure to strengthen → the central bank creates crowns to buy dollars → bank reserves rise → the overnight rate is pushed back down. Draining those reserves again attracts still more inflows.
>
| Option | What it gains | What it costs |
| --- | --- | --- |
| Keep peg and free flows | Stable exchange rate | Accepts a rate unsuited to home inflation |
| Keep peg, tighten the budget | Cools demand without breaking the trinity | Lower spending or higher taxes; weaker output |
| Let the crown strengthen or float | Own rate; cheaper imports | Loses the fixed rate; exporters are squeezed |
| Restrict inflows | Peg plus some rate control | Less foreign investment; leaks |
>
> **Why caution on rates:** the drought is a supply shock. Higher rates cannot grow food, and they reduce output. The case for tightening is stronger if second-round effects or rising inflation expectations appear.
>
> **Balance-of-payments angle:** the pressure here is from inflows, so reserves *rise*. Running out is not the problem; losing control of bank reserves and inflation is.

> [!question] 4. Spiral link (ch04.it02)  
> Under a float, a central bank chooses an overnight rate and uses its floor, ceiling, and open market operations to hit it. What changes under a believed peg with free capital?

> [!check]- Answer & Why  
> The **tools** are similar, but the **target** is no longer a free choice. The rate must sit near the anchor country's rate. Currency intervention also adds or removes bank reserves. If open market operations reverse this so as to hold a different rate, the currency pressure continues and may grow.

---

### Retention Anchors

**Lean primitives**

- **Three corners:** fixed exchange rate, free capital movement, independent monetary policy.
- **Three sides:** peg or union, float, capital controls.
- **First question for any case:** fixed against whom, and can money move?

**Causal edges**

- Believed peg + free capital → home rate ≈ anchor rate.
- Home rate too low → money leaves → reserves spent → bank reserves shrink → rate rises.
- Home rate too high → money enters → currency bought with new home money → bank reserves rise → rate falls.
- Float + foreign rate rise → currency tends to weaken → imports cost more.

**Refuted misconceptions**

- ✗ "Enough reserves let a country have all three." → Reserves buy time.
- ✗ "Floating blocks foreign shocks." → It changes the route and widens the choice of response.

**Next:** Thailand 1997, a closer look at what happens when a peg breaks.

## Thailand 1997: When a Peg Breaks

## Thailand 1997: When a Peg Breaks

### Advance Organizer

**Where you are:** Chapter 6 of 9, unit 41 of 54. You have seen how a central bank defends a fixed rate. This unit follows what happens when the defence fails.

**What you bring:**

- **Silicon Valley Bank:** being short of cash (liquidity) and being short of value (solvency) are different failures, and one can lead to the other.
- **Foreign asset position:** foreign-currency debt must be repaid in that currency, and lenders can suddenly stop renewing it.
- **Impossible trinity:** a country cannot have a fixed exchange rate, free capital movement and an independent interest rate all at once.

**Two links back.** In *Defending a Line*, reserves were limited and rate rises were painful. In the Northern Rock queues, a deposit was a bank's promise to pay. A peg is also a promise: the central bank offers dollars at a stated price, backed by a limited stock of them.

**The problem to solve:** how can a change in one price ruin companies, then banks, then neighbouring countries?

> [!question] Entry Prediction  
> A Bangkok developer borrows $10 million when $1 costs 25 baht. It builds apartments and collects rent in baht. Later, $1 costs 50 baht. The buildings have not changed.
>
> Commit to an answer: (a) What happens to the debt measured in baht? (b) Should the developer's Thai lender care? (c) Could a neighbouring country be hit, even though nothing inside it changed that day?

> [!check]- Answer & Why  
> **(a)** It doubles, from 250 million to 500 million baht, because each dollar owed now takes twice as many baht.
>
> **(b)** Yes. The developer earns baht, so a heavier debt makes it less likely that the lender gets repaid.
>
> **(c)** Yes. Investors may ask who else borrowed this way, and may pull money out before finding out.

### Concrete-to-Abstract Model

#### 1. The case: Thailand before July 1997

Thailand held the baht near 25 per dollar for more than a decade. Interest rates on dollar loans were lower than on baht loans. Uncovered interest parity says such a gap should compensate for the risk that the baht falls. A long-lasting peg encouraged borrowers to treat that risk as close to zero. [frbsf](https://www.frbsf.org/research-and-insights/publications/economic-letter/lessons-from-thailand)

So Thai banks and **finance companies** (lenders that were not full banks) borrowed abroad and lent heavily at home, much of it into property. Their lending was not just passing savers' cash along. When a bank lends, it creates a new deposit, and foreign funding helped that lending grow.

The weak spots built up:

- **External:** in 1996 the current account deficit reached 8.0 per cent of GDP, and short-term loans made up half of external debt. [indiabudget](https://www.indiabudget.gov.in/budget_archive/es97-98/chap612.pdf)
- **Lenders:** the property boom stalled. In June 1997 the Bank of Thailand suspended the operations of 16 finance companies, including a very large one, Finance One. [newbagehot.yale.edu](https://newbagehot.yale.edu/node/310)
- **Reserves:** headline foreign reserves fell from $37.2 billion in December 1996 to $30.9 billion in June 1997. [frbsf](https://frbsf.org/economic-research/publications/economic-letter/1997/november/lessons-from-thailand)

> [!note] A deficit is not automatically a loss  
> A current account deficit means a country is financing part of its spending by borrowing or selling assets. That can build useful things. Thailand's danger lay in *how* it was financed (short-term, often in dollars) and *where* much of the money went.

#### 2. The attack

A **speculative attack** is a rush to sell a pegged currency in the expectation that the central bank will be unable to hold the rate.

Here is an illustrative trade. A trader borrows 250 million baht for one month at 2% interest, and immediately buys $10 million at 25. (Interest earned on the dollars is ignored.)

| One month later | $10 million buys back | Loan to repay | Trader's result |
| --- | --- | --- | --- |
| Peg holds at 25 | 250 million baht | 255 million | lose 5 million |
| Baht falls to 30 per dollar | 300 million baht | 255 million | gain 45 million |

The possible gain is nine times the possible loss. The trade breaks even, on average, if the chance of a break is only 10%. This is the **defence asymmetry** in numbers.

The Bank of Thailand bought baht with dollars. It also promised to sell dollars at set prices on *later* dates (called "forward" sales). By August it reported $23.4 billion of such promises, so the headline reserves badly overstated what was free to use. One later account puts usable reserves at just over USD 1 billion in July 1997. [frbsf](https://www.frbsf.org/research-and-insights/publications/economic-letter/1997/11/lessons-from-thailand/)[newbagehot.yale.edu](https://newbagehot.yale.edu/node/239)

The other defences had costs too. Higher interest rates squeezed the same weak borrowers. Meanwhile the central bank was lending baht to keep finance companies alive, adding to the very currency it was trying to support. On 2 July the peg was abandoned. In August the International Monetary Fund (IMF), which lends foreign currency to countries in trouble, approved a loan arrangement. [imf](https://www.imf.org/en/News/Articles/2015/09/14/01/49/pr9737)

#### 3. The blow to balance sheets

The **balance-sheet effect of depreciation** is the change in net worth that occurs when a currency falls and debts and assets are in different currencies. For a borrower with dollar debts and baht assets, debts swell and net worth shrinks.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 340" role="img" aria-label="Developer balance sheet before and after the baht falls from 25 to 50 per dollar">  
<rect x="0" y="0" width="640" height="340" fill="`#ffffff`" />  
<text x="320" y="22" text-anchor="middle" font-size="15" font-weight="bold" fill="`#111111`">Developer's balance sheet, million baht (svg_diagram)</text>  
<text x="145" y="325" text-anchor="middle" font-size="13" fill="`#111111`">Before: 25 baht per dollar</text>  
<text x="475" y="325" text-anchor="middle" font-size="13" fill="`#111111`">After: 50 baht per dollar</text>  
<line x1="30" y1="280" x2="610" y2="280" stroke="`#111111`" stroke-width="1.5" />  
<rect x="55" y="100" width="85" height="180" fill="`#cfe3f7`" stroke="`#1f5f99`" />  
<text x="97" y="190" text-anchor="middle" font-size="12" fill="`#111111`">Buildings</text>  
<text x="97" y="207" text-anchor="middle" font-size="12" fill="`#111111`">400</text>  
<rect x="150" y="167.5" width="85" height="112.5" fill="`#f6d5b0`" stroke="`#9a5a12`" />  
<text x="192" y="220" text-anchor="middle" font-size="12" fill="`#111111`">Debt 250</text>  
<rect x="150" y="100" width="85" height="67.5" fill="`#cdebd0`" stroke="`#2c7a3a`" />  
<text x="192" y="131" text-anchor="middle" font-size="12" fill="`#111111`">Net worth</text>  
<text x="192" y="147" text-anchor="middle" font-size="12" fill="`#111111`">+150</text>  
<rect x="385" y="100" width="85" height="180" fill="`#cfe3f7`" stroke="`#1f5f99`" />  
<text x="427" y="190" text-anchor="middle" font-size="12" fill="`#111111`">Buildings</text>  
<text x="427" y="207" text-anchor="middle" font-size="12" fill="`#111111`">400</text>  
<rect x="480" y="55" width="85" height="225" fill="`#f6d5b0`" stroke="`#9a5a12`" />  
<text x="522" y="190" text-anchor="middle" font-size="12" fill="`#111111`">Debt 500</text>  
<line x1="385" y1="100" x2="600" y2="100" stroke="`#b3261e`" stroke-width="1.5" stroke-dasharray="5 4" />  
<line x1="575" y1="55" x2="575" y2="100" stroke="`#b3261e`" stroke-width="2" />  
<line x1="569" y1="55" x2="581" y2="55" stroke="`#b3261e`" stroke-width="2" />  
<line x1="569" y1="100" x2="581" y2="100" stroke="`#b3261e`" stroke-width="2" />  
<text x="475" y="45" text-anchor="middle" font-size="12" fill="`#b3261e`">Debt exceeds assets: net worth −100</text>  
</svg>

Let $e$ be the number of baht per dollar. If nothing else is revalued:

$$
\Delta\,\text{net worth} = -(\text{dollar debts} - \text{dollar assets}) \times \Delta e
$$

For the developer: $-(10 - 0) \times (50 - 25) = -250$ million baht. Net worth goes from $+150$ to $-100$.

Cash flow breaks too. Suppose rent is 30 million baht a year and interest is $0.8 million. Interest costs rise from 20 million to 40 million baht, more than the rent. The developer is now **short of value and short of cash**.

#### 4. The structure

```mermaid
flowchart TD
    A["Weak spots: dollar debts, shaky lenders, committed reserves"] --> B["Doubt about the peg"]
    B --> C["Speculative attack: sell baht for dollars"]
    C --> D["Usable reserves run low"]
    D --> E["Peg breaks: more baht per dollar"]
    E --> F["Dollar debts swell in baht"]
    E --> G["Exports cheaper abroad: helps, with a delay"]
    F --> H["Borrowers default"]
    H --> I["Lenders lose capital"]
    I --> J["Credit crunch and recession"]
    J -->|"incomes fall"| H
    E --> K["Contagion: pressure on neighbours"]
```

**Invariant:** a depreciation does more balance-sheet damage the larger the *unmatched* foreign-currency debt and the larger the fall.

#### 5. Across the border

**Contagion** is the spread of crisis pressure from one economy to others. It can travel by three routes:

1. **Shared lenders** lose money or nerve in one country and cut lending across the region.
2. **Reassessment:** investors look for the same weak spots elsewhere.
3. **Trade competition:** once the baht is cheaper, neighbours' exports look relatively expensive, so markets expect their currencies to fall too.

The Philippines let the peso float on July 12, Malaysia gave up its exchange-rate defence on 14 July, and Indonesia floated on 14 August. South Korea came under heavy pressure later in the year. [goldmansachs](https://www.goldmansachs.com/our-firm/history/moments/1997-asia-financial-crisis.html)

| Currency | Loss of dollar value, July 1997 to January 1998 |
| --- | --- |
| Indonesian rupiah | 81% |
| Thai baht | 56% |
| Malaysian ringgit | 46% |
| Philippine peso | 41% |

These figures are from the St. Louis Fed, which also reports a 55% fall for the Korean won between October and late December. A 56% loss of dollar value means the price of a dollar in baht rose to about 2.3 times its old level, since $1 / (1 - 0.56) \approx 2.3$. [stlouisfed](https://www.stlouisfed.org/publications/regional-economist/january-1999/paper-tigers-how-the-asian-economies-lost-their-bite)

Spread was not automatic. Hong Kong held its fixed rate despite strong market pressure. [rba](https://www.rba.gov.au/publications/rdp/1998/1998-05/what-happened.html)

### Worked → Faded Practice + Misconception Repair

#### Worked example: from borrower to lender

An illustrative finance company, in million baht, has borrowed $8 million abroad and lent everything in baht.

| Item | At 25 | At 50 |
| --- | --- | --- |
| Loans (assets) | 1,000 | 1,000 |
| Dollar borrowing, $8m | 200 | 400 |
| Baht funding | 700 | 700 |
| **Capital** = assets − liabilities | **100** | **−100** |

1. **Find the mismatch.** It owes $8 million and holds no dollar assets. *Why:* only unmatched amounts change net worth.
2. **Revalue it.** $8 \times 50 = 400$. *Why:* the promise is in dollars, so its baht cost follows the exchange rate.
3. **Recompute capital.** $1000 - 400 - 700 = -100$. *Why:* capital is what absorbs losses, and here it is gone before any borrower has defaulted.
4. **Trace the spillover.** The lender fails or stops lending. *Why:* firms that rely on it lose credit, spend less and default elsewhere.

Thailand's version was severe: eventually 58 of Thailand's 91 finance companies were suspended. [frbsf](https://frbsf.org/economic-research/publications/economic-letter/1997/november/lessons-from-thailand)

#### Faded step 1: the lender that "matched" its currencies

> [!question] Your turn  
> A second lender owes $8 million and 700 million baht. It has lent 800 million baht, plus $8 million to developers who earn only baht. Its starting capital is 100 million baht.
>
> (a) Find its capital on paper at 50 baht per dollar. (b) Find it again if the dollar borrowers can repay only half.

> [!check]- Answer & Why  
> **(a)** Assets $= 800 + 400 = 1200$. Liabilities $= 400 + 700 = 1100$. Capital $= 100$, apparently unharmed.
>
> **(b)** The loss is half of 400, or 200. Capital $= 100 - 200 = -100$.
>
> **Why:** the lender passed the currency risk to borrowers who could not bear it. It came back as default risk.

#### Faded step 2: the exporter

> [!question] Your turn  
> An exporter has a factory worth 150 million baht, $1 million in cash and $4 million of debt. It sells $2 million of goods a year. The rate moves from 25 to 40. Assume dollar sales and the factory's baht value stay the same.
>
> Find net worth before and after, and yearly sales in baht. Did depreciation help or hurt?

> [!check]- Answer & Why  
> **Before:** $150 + 25 - 100 = 75$. **After:** $150 + 40 - 160 = 30$.
>
> **Sales:** 50 million baht rises to 80 million.
>
> **Why both:** yearly income (a flow) is worth more in baht, but the unmatched $3 million of debt (a stock) costs $3 \times 15 = 45$ million more. The firm may survive if lenders keep renewing its debt. A sudden stop could still sink it.

#### Misconception repair

**"Depreciation always boosts the economy because exports get cheaper."** The export gain is one channel among several.

| Channel | Effect | Timing |
| --- | --- | --- |
| Cheaper exports to foreigners | raises demand | builds slowly (J-curve) |
| Pass-through to import prices | raises inflation, cuts purchasing power | often fairly quick |
| Balance-sheet effect | cuts net worth and lending | revaluation is immediate |

Thailand's economy shrank severely in 1998, by 12 percent on one published figure (other data vintages show less). Its current account also swung into surplus, largely because imports collapsed. A surplus is not automatically a win either. [ebsco](https://www.ebsco.com/research-starters/history/asian-financial-crisis-1997)

**"Speculators alone caused it."** Speculators affected the timing and force of the attack. But the bet was attractive because reserves were committed, lenders were failing and dollar debts were exposed. Once doubt spread, Thai borrowers also had good reason to buy dollars. Think of *vulnerability plus trigger*. Panic can feed on itself, as at Northern Rock, and economists still debate how much of the Asian crisis was panic.

**"The government overspent like a careless household."** Thailand's government had been running budget surpluses, and the dangerous borrowing was mainly private. A government also differs from a household: it can tax, and its central bank can create baht. But it cannot create dollars, and the public can end up bearing private losses.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> The invented country of Kestria pegs at 4 crowns per dollar. Its central bank reports $12 billion of reserves, but $9 billion is already promised forward. Short-term dollar debt of $15 billion falls due this year. A typical builder owns property worth 30 million crowns and owes $5 million. A neighbour has just abandoned its own peg.
>
> 1. Why might traders attack the crown now?
> 2. The rate moves to 6. Find the builder's net worth before and after, then trace the damage to banks.
> 3. A minister says: "Speculators did this, and the cheaper crown will have us booming next quarter." Evaluate the claim.
> 4. Another neighbour, Orland, has large free reserves and firms that borrow in Orland's own currency. How would its exposure differ?

> [!check]- Answer & Why  
> **1.** Free reserves are about $12 - 9 = 3$ billion dollars against 15 billion falling due, or 20 cents per dollar owed. The neighbour's break prompts investors to look for this weakness. A held peg costs attackers little, while a broken one pays well.
>
> **2.** Before: $30 - 5 \times 4 = 10$ million. After: $30 - 5 \times 6 = 0$. The cushion is gone. Any further fall in property values means insolvency, then loan losses, lower bank capital, less lending, lower incomes and more defaults.
>
> **3.** Speculators may supply the trigger, but committed reserves and dollar debts supplied the vulnerability. Export gains take time, while debts are revalued at once. A quick boom is not a safe prediction.
>
> **4.** Orland can still face trade competition and investor nerves. But a fall in its currency would not inflate its firms' home-currency debts, and its reserves make a defence more credible. It might also let the currency fall, accepting some import-price inflation to avoid punishing interest rates.

### Retention Anchors

**Core primitives**

- **Speculative attack:** selling a pegged currency because the defence looks likely to fail.
- **Balance-sheet effect:** depreciation changes net worth when currencies are mismatched.
- **Contagion:** pressure spreads through shared lenders, reassessment and trade competition.

**Causal edges**

- Committed reserves → more credible bet against the peg.
- Peg break + unmatched dollar debt → lower net worth → defaults → weaker lenders → less credit.
- One break → scrutiny of similar neighbours.

**Boundary conditions**

- Little foreign-currency debt, or matching foreign-currency income and assets, weakens the damage.
- Matching on a lender's books is not enough if its borrowers are mismatched.
- An attack does not guarantee a break, and one break does not guarantee contagion.

**Next:** Argentina 2001–02 asks how an economy adjusts when it has no currency lever to pull.

## Argentina 2001–02: Adjusting Without a Currency Lever

## Argentina 2001–02: Adjusting Without a Currency Lever

### Advance Organizer

**Position:** Chapter 6, *Exchange-Rate Regimes and Currency Crises*. You have seen pegs, reserves and speculative attacks. This unit asks what happens when a country locks its peg into law and then suffers a bad shock.

**Two refreshers**

- **Phillips curve (ch03.it02):** in the short run, weak demand tends to bring higher unemployment and lower inflation.
- **Impossible trinity (ch06.it05):** a country cannot have a fixed exchange rate, free movement of money across borders and its own independent monetary policy all at once.

**Problem solved:** if the exchange rate cannot move, you will be able to trace what moves instead.

> [!question] Entry Prediction  
> Argentina has fixed 1 peso at 1 US dollar. A large trading partner, Brazil, then lets its currency fall sharply.
>
> 1. What takes most of the early strain: the exchange rate, consumer prices, or output and jobs?
> 2. Will Argentine consumer prices fall by about 1–2% a year or 15–20% a year?

> [!check]- Answer & Why  
> **Output and jobs**, with prices falling only about **1–2% a year**. The exchange rate is locked. Wages, rents and contract prices are set one at a time and resist cuts, so firms first sell less and employ fewer people.

### Concrete-to-Abstract Model

#### The starting bargain

After hyperinflation, the 1991 Convertibility Plan fixed the peso at parity with the dollar in a currency board-like arrangement. [imf](https://www.imf.org/external/np/ieo/2003/arg/)

A **currency board** is a system in which law fixes the exchange rate and local *base money* (cash plus banks' reserves) must be backed by foreign currency. The authority creates pesos mainly when it receives dollars. Argentina's version allowed some limited flexibility in the backing.

It worked at first: stabilization came quickly and growth averaged 6% a year through 1997. Then came outside shocks, including the Russian default in 1998 and Brazil's devaluation in January 1999. A **devaluation** is a sharp lowering of a currency's fixed or managed value. The US dollar was also strong, which pulled the peso up with it. [imf](https://www.imf.org/External/NP/ieo/2003/arg)[imf](https://www.imf.org/External/NP/ieo/2003/arg/index.htm)

#### One shoe factory

These numbers are illustrative. An Argentine pair of shoes sells for 40 pesos, or $40. A Brazilian pair sells for 48 reais.

| Brazil's exchange rate | Brazilian pair in dollars | Argentine pair in dollars |
| --- | --- | --- |
| 1.2 reais per dollar | $40.00 | $40 |
| 1.8 reais per dollar | $26.67 | $40 |

To match, the Argentine price must fall by one third. Because the peso cannot move, the factory has to cut its peso price. That requires cheaper wages, rent and supplies. If it cannot get them, it loses sales and lays off workers.

#### The structure

```mermaid
flowchart TD
    S["Shocks: strong US dollar, Brazil devalues, lenders grow wary"] --> P["Peg holds: exchange rate cannot move"]
    P --> D["Argentine goods stay expensive and demand weakens"]
    D --> J["Output and jobs fall"]
    J --> W["Wages and prices ease slowly"]
    W -. "relief is too small and slow" .-> D
    J --> T["Tax revenue falls and debt doubts grow"]
    W --> B["Debts weigh more against shrinking incomes"]
    B --> T
    T --> O["Lenders and depositors pull money out"]
    O --> R["Dollar reserves and money shrink, interest rates rise"]
    R --> D
    O --> F["Deposit freeze"]
    F --> X["Unrest and default"]
    X --> E["Peg abandoned and peso falls"]
```

Note the loop. Money leaving the country drains dollars, the board withdraws pesos, interest rates rise, and demand falls further. The central bank cannot freely offset this.

#### Two ways to become cheaper

**Internal devaluation** means lowering a country's costs relative to other countries through domestic wages and prices while the exchange rate stays fixed.

<!-- tapestry-visual:start id=ch06.it07.v1 -->
![Left: one lever lowers many price tags together. Right: the lever is locked and tags are changed one at a time as a jobless queue grows.](Attachments/ch06_it07_v1.jpg)
*A floating rate moves one price; internal devaluation needs many prices to move.*
<!-- tapestry-visual:end id=ch06.it07.v1 -->

In the picture, the **lever** is the exchange rate and each **tag** is a separately negotiated wage or price. The analogy breaks in two places. Pulling the lever is not free, because imports become dearer and foreign-currency debts grow. Real wages and prices are also linked by contracts rather than changed independently.

**Invariant:** *a peg holds one price still; it does not remove the pressure to adjust.* The pressure shows up in wages, prices, jobs, interest rates, reserves or debt.

#### What the data show

| Year | Consumer prices | Unemployment | Poverty |
| --- | --- | --- | --- |
| 1998 | +0.7% | 12.4% | 25.9% |
| 1999 | −1.8% |  |  |
| 2000 | −0.7% |  |  |
| 2001 | −1.5% | 18.3% | 38.3% |
| 2002 | +41.9% | 23.6% | 57.5% |

- **Prices:** the IMF (International Monetary Fund, which lends to countries short of foreign currency) reports end-of-year price changes of 0.7% in 1998, −1.8% in 1999, −0.7% in 2000, −1.5% in 2001 and 41.9% in 2002. [imf](https://www.imf.org/en/news/articles/2015/09/28/04/53/pn0388)
- **Jobs and poverty:** a US congressional committee report shows unemployment, not counting emergency relief workers, rising from 12.4% to 18.3% and then 23.6%, and poverty rising from 25.9% to 38.3% and then 57.5%. [webharvest](https://webharvest.gov/peth04/20041015064955/http://www.house.gov/jec/imf/06-13-03long.pdf)
- **Output:** real GDP fell about 4¼% across 1999–2000 and 4½% in 2001, then 10.9% in 2002. [imf](https://www.imf.org/en/news/articles/2015/09/28/04/53/pn0388)[archive.nyu.edu](https://archive.nyu.edu/bitstream/2451/25951/2/Brechner_2005.pdf)

### Worked → Faded Practice + Misconception Repair

#### Worked example: how slow is internal devaluation?

**Question:** suppose Argentina needed prices 25% lower relative to competitors. Assume competitors' prices stay flat.

**Step 1: measure the actual fall.** Percent changes compound, so multiply them:

$$
0.982 \times 0.993 \times 0.985 \approx 0.960
$$

Prices fell only about **3.9%** in three years.

**Step 2: find the yearly pace.** This is about **1.3% a year**, since $0.987^3 \approx 0.96$.

**Step 3: project it.** After ten years at that pace, $0.987^{10} \approx 0.88$, a fall of only about 12%. Reaching 25% would take **more than two decades**. This is a thought experiment, not a forecast.

**Step 4: compare a market fall.** Take a round rate of 3.5 pesos per dollar. Let the shoes' peso price rise with 2002 inflation: $40 \times 1.419 = 56.76$ pesos.

$$
\frac{56.76}{3.5} \approx 16.22 \text{ dollars}
$$

The dollar price falls about **59%**, even after higher peso prices offset part of the depreciation.

**Step 5: state the trade-off.** Depreciation is much faster, but it is not painless. Real wages fell 23.7% in 2002. [webharvest](https://webharvest.gov/peth04/20041015064955/http://www.house.gov/jec/imf/06-13-03long.pdf)

#### From bank stress to deposit freeze

Recall Northern Rock (ch01.it01): your account balance is a bank's promise, not a box of your cash. Banks also create deposits when they lend, so deposits can far exceed base money.

| Illustrative position | Amount |
| --- | --- |
| Dollars held by the currency board | 20 billion |
| Base money it backs | 20 billion |
| Total bank deposits | 80 billion |

The board can fully back base money while covering only a quarter of deposits. If many depositors demand dollars, banks cannot pay them all. The board cannot print dollars, and its rules sharply limit peso lending of last resort.

A **deposit freeze** restricts withdrawals or transfers even though balances still appear in accounts. In December 2001, Argentina's version, nicknamed the *corralito*, limited withdrawals to 250 pesos per account each week. It slowed the run, but it also trapped people's spending money and helped ignite unrest. It restricted the free movement of money, one corner of the trinity. [archive.nyu.edu](https://archive.nyu.edu/bitstream/2451/25951/2/Brechner_2005.pdf)

#### How the regime ended

1. **December 2001:** deposit freeze, mass protests, the president's resignation and default on government debt. [ieo.imf.org](https://ieo.imf.org/-/media/IEO/Files/evaluations/completed/07-28-2004-report-on-the-evaluation-of-the-role-of-the-imf-in-argentina-1991-2001/07292004report.ashx)
2. **January 2002:** the convertibility law was ended, with a temporary two-rate system including an official 1.40 rate. [archive.nyu.edu](https://archive.nyu.edu/bitstream/2451/25951/2/Brechner_2005.pdf)
3. **February 2002:** the rates were merged into a float. [archive.nyu.edu](https://archive.nyu.edu/bitstream/2451/25951/2/Brechner_2005.pdf)
4. **Afterward:** the peso fell to nearly 4 per dollar before recovering part of the loss. [jec.senate.gov](https://www.jec.senate.gov/public/_cache/files/5fbf2f91-6cdf-4e70-8ff2-620ba901fc4c/argentina-s-economic-crisis---06-13-03.pdf)

Like Sri Lanka in 2022 (ch05.it05), Argentina had made foreign-currency promises it could not meet when dollars and lenders ran short.

#### Faded step: who absorbs the devaluation?

Many banks had lent dollars to people who earned pesos. A fall in the peso would raise those borrowers' debts relative to income, the **balance-sheet effect**. The government instead forced conversion into pesos: dollar deposits at 1.4 pesos per dollar and dollar debts at 1.0. [Wikipedia](https://www.wikipedia.org/wiki/Corralito)

> [!question] Complete steps 2–4  
> A bank has a $10,000 loan and a $10,000 deposit. Ignore later inflation adjustments and use 3.5 pesos per dollar as the market rate.
>
> 1. **Given:** the loan becomes 10,000 pesos.
> 2. The deposit becomes ______ pesos, worth $______ at the market rate.
> 3. The borrower's debt is now worth $______.
> 4. The bank's new peso gap is ______.

> [!check]- Answer & Why  
> 2. **14,000 pesos, worth $4,000.** The saver loses 60% of the original dollar value.  
> 3. **About $2,857.** The borrower's dollar-equivalent debt falls by about 71%.  
> 4. **4,000 pesos.** The bank now owes 14,000 but is owed only 10,000.
>
> **Why:** converting the two sides at different rates opens a hole in the bank's balance sheet. The government issued bonds to banks to cover the difference, moving that cost onto the public debt. Devaluation losses do not disappear; rules determine who bears them. [repositorio.cepal.org](https://repositorio.cepal.org/bitstreams/70cc123f-05b1-494f-bcab-06257885f273/download)

#### Misconception repair

**"Tying a currency to the dollar removes crisis risk."** False. It can reduce inflation and day-to-day exchange-rate movement. It cannot guarantee export demand, government solvency, lenders' confidence or enough dollars for every deposit. It can also encourage dollar borrowing by peso earners. The IMF noted that banks were heavily exposed through government default and dollar loans to peso earners. [imf](https://www.imf.org/en/news/articles/2015/09/28/04/53/pn0388)

**"Cutting wages and prices works as quickly and painlessly as depreciation."** False. A market depreciation reprices domestic goods abroad almost immediately. Domestic cuts require many renegotiations. Meanwhile unemployment rises, and falling incomes make fixed debts heavier.

**Do not overcorrect:** abandoning a peg is also costly, especially with large foreign-currency debts. The IMF's independent evaluators concluded that resources spent defending the peg could have been better used to soften the costs of leaving it. They also faulted policymakers for not correcting weaknesses early enough, so the peg was not the only cause. [ieo.imf.org](https://ieo.imf.org/-/media/ieo/files/evaluations/completed/07-28-2004-report-on-the-evaluation-of-the-role-of-the-imf-in-argentina-1991-2001/pr0402.pdf)

### Exit Check (Production & Transfer)

> [!question] 1. Causal explanation  
> Explain how a fixed exchange rate can turn a foreign competitor's devaluation into a domestic banking crisis. Use at least four links.

> [!check]- Answer & Why  
> Competitor devalues → home goods become relatively expensive → sales and jobs fall → incomes and tax revenue fall → loan and government default risk rises → depositors and lenders withdraw → dollar reserves shrink and interest rates rise → banks face a run.
>
> **Why it matters:** the peg blocks the exchange-rate response, while weak activity and capital flight reinforce each other. This chain is a serious risk, not an automatic outcome.

> [!question] 2. Transfer: evaluate a new decision  
> A country runs a currency board at 1 crown per euro. Its main competitor depreciates by 20%. Local firms earn crowns but owe euros. Reserves cover all base money but only 30% of deposits. The central bank announces: "We will keep the peg. A 5% public-sector wage cut will quickly restore competitiveness, and our backing rules rule out a bank crisis."
>
> Assess both claims and the trade-off.

> [!check]- Answer & Why  
> **Competitiveness claim:** doubtful. A public-sector wage cut does not directly reprice exporters' goods and may spread slowly to private costs. It is also likely to reduce spending. Five percent is small beside the competitive shock, although the exact price gap depends on currencies, trade shares and inflation.
>
> **Banking claim:** false. Backing base money is not the same as backing all deposits. Withdrawals can exceed liquid foreign currency, and lender-of-last-resort support is restricted.
>
> **Trade-off:** keeping the peg protects the crown value of euro debts and may preserve confidence, but shifts adjustment to jobs and incomes. Leaving could restore competitiveness faster, but would raise the burden of unconverted euro debts and could cause defaults.
>
> **Balance-of-payments constraint:** any excess of foreign-currency payments over receipts must be met by new foreign funds or reserves. If both run short, spending must fall, the currency arrangement must change, or payments are restricted or missed.
>
> **Evidence to check:** reserve losses, debt coming due, deposit withdrawals, wage flexibility, export response and fiscal balance.

### Retention Anchors

**Core primitives**

- **Currency board:** a legally fixed rate with foreign-currency backing for base money.
- **Internal devaluation:** becoming relatively cheaper through domestic wages and prices.
- **Deposit freeze:** a restriction on access to bank balances.

**Causal edges**

- Peg + adverse shock + sticky wages and prices → lower output and more unemployment.
- Falling incomes + fixed debts → heavier debt burden → default risk.
- Capital flight under a currency board → less money → higher interest rates → weaker demand.
- Depreciation + foreign-currency debt + local-currency income → balance-sheet damage.

**Boundary conditions**

- Internal devaluation works better when wages and prices are flexible, debts are modest and foreign demand is strong. Even then it can be costly.
- A currency board is stronger with ample reserves, sound banks and sustainable government finances. It still does not cover every promise.
- Argentina shows how these weaknesses can combine. It does not show that every peg must fail.

## Chapter 6 Synthesis: Exchange-Rate Regimes and Currency Crises

> **[Inference] This label applies to the whole sheet.** The links between units, the scenarios and the answers are my own reasoning from your unit anchors. [Unverified] I have not independently checked the historical claims in those anchors. All countries, currencies and numbers in the practice problems are invented.

### Cross-Unit Mental Model Map

**Check these prerequisites first.** Can you say which currency is being priced, what a peg promises, and why a higher interest rate might attract money? If not, revisit the first three units.

**Notation:** $S$ and $e$ mean *units of home currency per one unit of foreign currency*. When they **rise**, the home currency **depreciates** (buys less).

**Your learning arc:** price of a currency → defending that price → why money moves → what a move does to prices → choosing a regime → what happens when the choice comes under strain.

**Concrete story first:** the anchor country raises its interest rate, money starts to leave the pegged country, and its central bank must decide what to give up. The map follows that decision.

```mermaid
flowchart TD
    A["Shock: higher foreign rate, bad news, or new doubts"] --> B["Selling pressure on home currency"]
    T["Trinity: with a believed peg and free capital, home rate stays near anchor rate"] --> C
    B --> C{"What is the arrangement?"}
    C -->|"Float"| D["Currency depreciates"]
    C -->|"Peg or currency board"| E["Defence: reserves fall and interest rates rise"]
    C -->|"Capital controls"| X["Money movement is restricted"]
    E --> F{"Is the defence believed and bearable?"}
    F -->|"Yes"| G["Peg holds, at a cost to borrowing, spending and jobs"]
    F -->|"No"| H["Speculative attack"]
    H -->|"if defence fails"| I["Peg breaks"]
    I --> D
    I -.->|"may spread"| O["Contagion to similar countries"]
    G -->|"if home costs stay too high"| J["Internal devaluation: unemployment and heavier debts"]
    J -->|"can feed doubts"| H
    D --> K["Pass-through: import prices, then consumer prices"]
    D --> L["Real depreciation: home goods relatively cheaper"]
    K -.->|"erodes part of it"| L
    L --> M["Trade balance: may fall first, then improve"]
    D --> N["Unmatched foreign-currency debt: net worth falls"]
    N --> P["Defaults, weaker lenders, less credit"]
```

### Side-by-Side Discrimination Table

A **devaluation**, used below, is an official lowering of a pegged currency's value.

| Don't confuse | First idea: use when... | Second idea: use when... | Failure mode |
| --- | --- | --- | --- |
| **Nominal** vs **real exchange rate** | Nominal: comparing two currencies' prices | Real: comparing the prices of goods across countries | Treating a 20% currency fall as a 20% gain in competitiveness |
| **Depreciation** vs **devaluation** vs **internal devaluation** | Depreciation: the market price falls. Devaluation: officials lower the peg | Internal devaluation: the peg stays, while wages and prices adjust | Thinking a fixed rate means relative prices cannot change |
| **Foreign reserves** vs **bank reserves** | Foreign: the central bank's ammunition for supporting its currency | Bank: commercial banks' balances at the central bank | Missing that selling foreign reserves also drains bank reserves unless replaced |
| **Defending a weak** vs **a strong currency** | Weak: sell foreign money, which can run out | Strong: create home money, which the central bank can keep doing | Reading unlimited *ability* as unlimited *commitment* |
| **Interest parity** vs **carry trade** | Parity: a benchmark where expected returns match | Carry trade: a bet that the exchange rate won't erase the rate gap | Calling the rate gap a guaranteed profit |
| **Pass-through** vs **J-curve** | Pass-through: how much a currency move reaches prices | J-curve: how the trade balance moves over time | Expecting all prices and quantities to react at once |
| **Currency board** vs **currency union** | Board: own currency, legally fixed and backed | Union: a shared currency | Assuming a board's backing covers every bank deposit or debt |
| **Competitiveness effect** vs **balance-sheet effect** | Competitiveness: relative goods prices | Balance sheet: assets, debts and income in different currencies | Concluding that depreciation must help |
| **Speculative attack** vs **contagion** | Attack: pressure on one peg | Contagion: pressure spreading to others | Assuming one break guarantees the next |

### Interleaved Practice Set

Try each one aloud before opening the answer. The problems get harder as you go.

> [!question] Problem 1: How big was the depreciation?  
> In Norda, the price of one anchor-currency unit rises from 10 nor to 12 nor. An imported machine part rises from 50 nor to 57 nor, while its foreign supplier's price stays the same. Over the same period, Norda's overall prices rise 8% and foreign prices rise 2%.
>
> 1. By what percentage did the nor lose value against the anchor?
> 2. What was the pass-through to this part's price?
> 3. By how much did the real exchange rate change?

> [!check]- Answer & Why
>
> 1. One nor was worth 1/10 of an anchor unit and is now worth 1/12. It lost about **16.7%**. The price of foreign currency rose **20%**. These differ because they measure opposite quotes.
> 2. The part's price rose 14%, and the exchange rate $e$ rose 20%. Pass-through is $14/20 =$ **70%**, for this one import over this period.
> 3. Use the ratio formula:
>
>    $$
>    \frac{q_{new}}{q_{old}} = \frac{1.20 \times 1.02}{1.08} \approx 1.133
>    $$
>
>    $q$ rose about **13.3%**, a real depreciation. Home inflation eroded part of the nominal move.

> [!question] Problem 2: How long can Belmar wait?  
> Belmar has a believed peg and free capital movement. The anchor rate rises from 3% to 5%, but Belmar's central bank wants to stay at 3%. It has 60 billion in foreign reserves, of which 20 billion is already committed elsewhere. Outflows are 5 billion a month.
>
> 1. Why is money leaving?
> 2. What is the runway?
> 3. If the central bank keeps replacing the drained bank reserves, what happens?
> 4. What are its three broad ways out?

> [!check]- Answer & Why
>
> 1. With no expected exchange-rate change, anchor assets now pay about 2 percentage points more.
> 2. Usable reserves are $60 - 20 = 40$, so $40/5 =$ **8 months**, not 12. This holds only if behaviour stays the same. An attack could shorten it sharply.
> 3. Replacing bank reserves stops the home rate from rising. The rate gap remains, so foreign reserves keep draining.
> 4. It can **raise the rate** (keep the peg, accept weaker demand), **float** (choose its own rate, accept currency movement), or **restrict capital movement** (try to keep both the peg and its own rate).

> [!question] Problem 3: One currency move, two victims  
> The exchange rate starts at 10 tem per fen.
>
> - An investor borrows 1,000 fen at 2%, converts to tem and lends at 9% for one year.
> - A firm in the tem country has assets worth 15,000 tem and owes 1,000 fen. Its income is in tem.
>
> After a year, the rate is 12 tem per fen. Find the investor's result, the break-even exchange rate and the change in the firm's net worth. For simplicity, ignore the firm's interest and hold its assets unchanged. Then say how trouble could spread.

> [!check]- Answer & Why  
> **Investor:** $1{,}000 \times 10 = 10{,}000$ tem, which grows to 10,900 tem. At 12, that buys about 908.3 fen. The investor owes 1,020 fen, so loses about **111.7 fen**.
>
> **Break-even:** $10{,}900/1{,}020 \approx$ **10.69 tem per fen**. This is also the future rate that uncovered interest parity implies.
>
> **Firm:** Net worth was $15{,}000 - 10{,}000 = 5{,}000$ tem. It is now $15{,}000 - 12{,}000 = 3{,}000$ tem, a **40% fall**.
>
> **Spread:** Other investors may be forced to close trades, selling more tem. Firm defaults may weaken lenders. Shared lenders or reassessment may then put pressure on similar countries. None of this is automatic.

> [!question] Problem 4: Same shock, different arrangements  
> Foreign demand falls equally for Aria and Brisa. Aria floats. Brisa has a currency board. Wages in both adjust slowly.
>
> 1. Trace the likely adjustment in each.
> 2. Now suppose Aria's firms owe large foreign-currency debts but earn local currency. Does your comparison change?

> [!check]- Answer & Why
>
> 1. **Aria:** its currency is likely to depreciate, and its central bank has room to cut rates. Exports become relatively cheaper, though import prices rise and the trade balance may worsen first.  
>    **Brisa:** its nominal rate stays fixed. Relative prices must adjust through slow-moving wages and prices, so lower output and higher unemployment are likely. Falling incomes make fixed debts heavier.
> 2. **Yes.** Depreciation now damages Aria's balance sheets, which could offset or outweigh the trade benefit and limit its willingness to cut rates. Floating widens the choice of response, but it does not make the response painless.

### Novel Transfer Challenge

This reverses the usual crisis: the currency is under pressure to **rise**.

> [!question] The ceiling comes off  
> Money is pouring into Veld. Its central bank promises that one anchor unit will not fall below 1.20 veld, which limits how strong the veld can become. Capital moves freely.
>
> The bank accumulates foreign assets worth 500 billion veld. Households in neighbouring Korrin have borrowed in veld because its interest rate is low, but they earn Korrin's currency, the kor.
>
> One day the bank unexpectedly drops the promise:
>
> - The price of one anchor unit falls from 1.20 to 1.02 veld.
> - The price of one veld rises from 5.00 to 6.00 kor.
>
> 1. How was the promise defended, and could the bank have been forced to abandon it by running out of money?
> 2. What happens to the veld value of the 500 billion in foreign assets?
> 3. A household owes 100,000 veld. What happens to its debt in kor?
> 4. What might happen to Veld's import prices, exporters and inflation?
> 5. Does this guarantee a crisis in Korrin?

> [!check]- Answer & Why
>
> 1. The bank **created veld and bought foreign assets**. It could not run out of veld it can create. It could still *choose* to stop, for example if the growing balance sheet, loss exposure or inflation risk looked too costly.
> 2. The veld value falls by $1 - 1.02/1.20 = 15\%$. The loss on 500 billion is **75 billion veld**, assuming the assets' foreign-currency values are unchanged.
> 3. Debt rises from **500,000 kor to 600,000 kor**, up 20%, with no new borrowing. This is a balance-sheet effect from a currency mismatch.
> 4. Imports are likely to become cheaper, to the extent of pass-through. Exporters face pressure as their goods become relatively expensive. Inflation is likely to be lower than otherwise. Trade quantities may take time to respond.
> 5. **No.** It depends on how many borrowers are unhedged, how large their debts are relative to income, and how much loss lenders can absorb. Lenders are exposed even if their own books are in kor, if their borrowers are mismatched.
>
> **Why the jump could be sharp:** investors had expected the promise to hold, so dropping it was news.

**Readiness check:** without looking, explain for any case *who gives up what, who owes which currency, and what takes time to adjust*. If one of these is hard, go back to the trinity, balance-sheet effects, or pass-through and the J-curve respectively.


# Tariffs, Trade Transmission, and Trade Rules

## The 2018–19 Tariff War: Steel, Soybeans, Retaliation

## The 2018–19 Tariff War: Steel, Soybeans, Retaliation

### Advance Organizer

**Where you are.** This unit opens the study of tariffs and trade rules. It asks one practical question: **when a government taxes imports, who pays, and what happens next?**

**What you bring**

- **Supply and demand:** a price settles where the quantity buyers want matches the quantity sellers offer, and a new cost to sellers shifts their supply.
- **Two long deficits:** Australia and pre-2010 Greece showed that a deficit has to be judged by how it is financed and whether that financing can last.
- **The multiplier:** one person's spending is another's income, so a fall in spending can spread.

**Words you need first.** An **import** is bought from abroad, an **export** is sold abroad, and **home** or **domestic** producers are those inside the country. **Customs** is the government agency that collects charges at the border.

| New concept | Plain meaning |
| --- | --- |
| **Tariff** | A tax on an imported good, collected as it enters |
| **Retaliation** | Another country answers with its own tariffs on your exports |
| **Trade diversion** | Buyers switch from a tariffed source to a different one |

> [!question] Entry Prediction  
> A U.S. firm buys a ton of foreign steel priced at $800. The U.S. puts a 25% tariff on it.
>
> 1. Who hands the $200 to whom?
> 2. What might happen to the price of U.S.-made steel, on which no tariff is collected?
> 3. If another country retaliates, could a U.S. soybean farmer be hurt?

> [!check]- Answer & Why
>
> 1. The **U.S. importer** pays U.S. Customs. Who ends up bearing the cost is a second question, answered by watching prices.
> 2. It can **rise**. Its foreign rival has become more expensive, so home mills can charge more and still find buyers.
> 3. **Yes.** A retaliating government chooses its own list of targets, which need not involve steel at all.

### Concrete-to-Abstract Model

#### The episode

There were two overlapping fronts.

**Front 1: metals.** In March 2018 the U.S. imposed tariffs of 25% on certain steel imports and 10% on certain aluminum imports. Canada and Mexico were spared at first, but the tariffs applied to them from June 1, 2018. China answered in April 2018 with tariffs mostly on farm goods such as pork, fruit and tree nuts. Canada and the European Union also retaliated. [special topic +2](https://www.usitc.gov/research_and_analysis/trade_shifts_2018/special_topic.htm)

**Front 2: China.** In July 2018, citing concerns about China's technology and intellectual-property policies, the U.S. put a 25% tariff on $34 billion of Chinese imports. China responded with 25% tariffs covering U.S. farm products, including soybeans. Both sides escalated further through 2019. [everycrsreport](https://www.everycrsreport.com/reports/R45929.html)[jetro](https://www.jetro.go.jp/ext_images/theme/wto-fta/news/pdf/w_c_monthly_report-201807.pdf)

So the soybean tariff was mainly an answer to the China front, not to the steel tariff itself. These are the 2018–19 measures, and U.S. tariff policy has changed since.

#### The structure


```mermaid
flowchart TD
    T["US tariffs on imports"] --> C["US importer pays US Customs"]
    T --> P["Price of the good rises at home"]
    P --> M["Home producers gain sales and price"]
    P --> U["Households and firms that buy it pay more"]
    U --> J["Higher prices, fewer sales, or fewer jobs"]
    T --> R["Partners retaliate"]
    R --> X["US exporters lose sales"]
    X --> F["Exporter incomes fall"]
    F --> S["Local spending falls (multiplier)"]
    R --> D["Trade diversion: buyers use other suppliers"]
```

**The invariant:** a tariff is collected at one point, but its effects travel along **prices** (to buyers and rival producers) and along **retaliation** (to exporters).

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the steel ledger

The numbers here are invented to keep the arithmetic clean.

**Before:** steel costs $800 a ton, home or foreign. U.S. users buy 100 tons: 70 from home mills and 30 imported.

**After a 25% tariff:** suppose the foreign seller still charges $800 before tax. An imported ton now costs $800 \times 1.25 = 1{,}000$ dollars. Home steel also rises to $1,000. Users buy 95 tons: 80 from home and 15 imported.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 410" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Steel market before and after a 25 percent tariff (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="410" fill="`#ffffff`" />  
<rect x="70" y="90" width="384" height="120" fill="`#bfdbfe`" />  
<rect x="454" y="90" width="72" height="120" fill="`#fde68a`" />  
<line x1="70" y1="30" x2="70" y2="330" stroke="`#111827`" stroke-width="2" />  
<line x1="70" y1="330" x2="610" y2="330" stroke="`#111827`" stroke-width="2" />  
<line x1="70" y1="210" x2="600" y2="210" stroke="`#374151`" stroke-width="2" />  
<line x1="70" y1="90" x2="600" y2="90" stroke="`#b91c1c`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="370" y1="300" x2="470" y2="50" stroke="`#1d4ed8`" stroke-width="3" />  
<line x1="518" y1="50" x2="568" y2="300" stroke="`#047857`" stroke-width="3" />  
<g fill="`#111827`" font-size="13">  
<text x="14" y="22">Price per ton</text>  
<text x="62" y="214" text-anchor="end">$800</text>  
<text x="62" y="94" text-anchor="end">$1,000</text>  
<text x="80" y="82">Price with tariff</text>  
<text x="80" y="228">Price before tariff</text>  
<text x="230" y="145" text-anchor="middle" font-weight="bold">Extra to home mills</text>  
<text x="230" y="165" text-anchor="middle">80 tons × $200 = $16,000</text>  
<text x="490" y="145" text-anchor="middle" font-weight="bold">Customs</text>  
<text x="490" y="165" text-anchor="middle">$3,000</text>  
<text x="290" y="290">Home supply</text>  
<text x="574" y="290">Demand</text>  
<text x="406" y="346" text-anchor="middle">70</text>  
<text x="454" y="346" text-anchor="middle">80</text>  
<text x="526" y="346" text-anchor="middle">95</text>  
<text x="552" y="346" text-anchor="middle">100</text>  
<text x="600" y="346">tons</text>  
<text x="300" y="372" text-anchor="end">Imports after: 15 tons</text>  
<text x="300" y="396" text-anchor="end">Imports before: 30 tons</text>  
</g>  
<line x1="454" y1="368" x2="526" y2="368" stroke="`#b45309`" stroke-width="5" />  
<line x1="406" y1="392" x2="550" y2="392" stroke="`#374151`" stroke-width="5" />  
</svg>

| Step | Calculation | Why it happens |
| --- | --- | --- |
| 1. Tariff per imported ton | $0.25 \times \$800 = \$200$ | The tax is a share of the import price |
| 2. Revenue to Customs | $15 \times \$200 = \$3{,}000$ | Collected only on tons still imported |
| 3. Extra collected by home mills | $80 \times \$200 = \$16{,}000$ | They charge more on **every** ton they sell |
| 4. Extra paid by users | $95 \times \$200 = \$19{,}000$ | All tons they still buy cost more |
| 5. Check | $\$3{,}000 + \$16{,}000 = \$19{,}000$ | Each extra dollar paid goes to someone |

Three things to notice:

- Users pay far more than the government collects.
- The $16,000 is not all profit, because producing 10 more tons costs the mills more.
- Users also lose out on the 5 tons they no longer buy. The foreign seller loses too, selling 15 tons instead of 30.

#### Faded step: the foreign seller cuts its price

Now suppose the foreign seller lowers its pre-tariff price to **$720** to protect sales. Users buy 98 tons: 76 from home and 22 imported. Home steel sells at the same price as taxed imports.

> [!question] Fill in the ledger
>
> 1. What are the tariff per imported ton and the new U.S. price?
> 2. Of each tariff payment, how much do U.S. buyers bear, and how much does the foreign seller bear?
> 3. Find Customs revenue, the extra paid by all users, and the extra collected by home mills (each compared with the old $800 price).

> [!check]- Answer & Why
>
> 1. The tariff is $0.25 \times \$720 = \$180$, so the U.S. price is $900.
> 2. Buyers bear $\$900 - \$800 = \$100$. The seller bears $\$800 - \$720 = \$80$. Together they make up the $180.
> 3. Revenue is $22 \times \$180 = \$3{,}960$. Users pay an extra $98 \times \$100 = \$9{,}800$. Home mills collect an extra $76 \times \$100 = \$7{,}600$.
>
> **Why:** of the $3,960 in revenue, buyers bear $22 \times \$100 = \$2{,}200$ and the foreign seller bears $22 \times \$80 = \$1{,}760$. Buyers also pay $7,600 to home mills, and Customs collects none of that.

#### Misconception 1: "The exporting country pays the tariff at the border"

**The repair:** separate two questions.

- **Who sends the money?** The importer pays its own country's Customs.
- **Who bears the cost?** A foreign seller bears part of it only if it lowers its pre-tariff price or otherwise earns less.

For 2018 as a whole, one major study found that prices of targeted imports did not fall before tax, so the tariff landed on U.S. buyers. It estimated that consumers and firms buying imports lost $51 billion. After counting tariff revenue and producer gains, the net national loss was $7.2 billion, or 0.04% of GDP. The net figure is small beside the whole economy, but it hides much larger amounts changing hands. [nber](https://www.nber.org/index%2Ephp/papers/w25638)

Steel is an important exception. A longer-run study found that foreign steel exporters lowered their prices substantially, so that foreign countries bore close to half the cost of the steel tariffs. So "foreigners never pay" is also too strong. The split has to be measured. [nber](https://www.nber.org/papers/w26610.pdf)

#### Misconception 2: "A tariff affects only the product it targets"

**Goods bought alongside it.** A separate 2018 tariff hit washing machines. Washer prices rose nearly 12%, and dryer prices rose by a similar amount even though dryers were not tariffed. U.S. brands raised prices too. The study estimated about 1,800 added jobs, at a yearly cost to consumers of around $815,000 per job. [nber](https://www.nber.org/papers/w25767.marc)[aeaweb](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)

**Firms that use it.** A machinery maker that buys steel now has higher costs, so its supply curve shifts left. A Federal Reserve study found that manufacturing industries more exposed to the tariffs had relative falls in employment. The gain from protection was outweighed by higher costs and retaliation. [ec.europa.eu](https://ec.europa.eu/newsroom/trade/redirection/item/877522)

**Exporters who never touched it.** This brings us to soybeans.

#### Soybeans: retaliation, then diversion

A tariff makes U.S. beans dearer to Chinese buyers. Demand for U.S. beans shifts left, and Brazil can supply instead.

- Brazil's share of China's soybean imports rose from 53% in 2017 to 76% in 2018, while the U.S. share fell from 35% to 19%. That switch is **trade diversion**. [everycrsreport](https://www.everycrsreport.com/files/20190913_R45903_70ad9bd9bac0df5327830fe4dab9700e372d0905.html)
- U.S. farm export losses from all retaliation exceeded $27 billion from 2018 through 2019. China accounted for about 95%, and soybeans for nearly 71% of annualized losses. [ers.usda.gov](https://ers.usda.gov/webdocs/publications/102980/err-304_summary.pdf?v=6481.5)
- The government then paid farmers $23 billion for trade disruptions in 2018 and 2019. This shifted much of the farm loss onto the federal budget. It did not make the lost sales reappear. [gao](https://www.gao.gov/products/GAO-22-104259)

Diversion also happened on the U.S. side. In 2019, U.S. imports from Vietnam rose by $17.5 billion as imports from China fell. A tariff on one source does not guarantee that home producers get the business. [usitc](https://www.usitc.gov/research_and_analysis/trade_shifts_2019/us.htm)

> [!question] Faded step: connect the multiplier  
> A farm region's export sales fall by $100 million. In the simple model, the marginal propensity to consume (MPC, the share of an extra dollar of income that is spent) is 0.6. What is the total fall in spending? What if worried households also decide to save more?

> [!check]- Answer & Why  
> The multiplier is $1/(1-0.6) = 2.5$, so the total fall is $2.5 \times \$100\text{m} = \$250\text{m}$. The first $100 million is the lost sales, and the rest comes from successive cuts in spending.
>
> Extra saving cuts spending further, which lowers others' incomes (the paradox of thrift). A real region would likely see a smaller multiplier, since some spending leaks outside it, and government aid offsets part of the fall.

#### The macro view

| Channel | Direction | Main effect |
| --- | --- | --- |
| Dearer imports and materials | Short-run aggregate supply shifts left | Prices up, output down |
| Retaliation cuts exports | Aggregate demand shifts left | Output and jobs down |
| Buyers switch to home goods | Aggregate demand shifts right | Partial support to output |
| Aid to farmers | Aggregate demand shifts right | Cushions incomes, adds to the deficit |

A one-time tariff mainly causes a **one-time step up in the price level**. A central bank may look through it. It becomes a lasting inflation problem if expectations or wage and price setting start to feed on it.

### Exit Check (Production & Transfer)

> [!question] Explain and apply (invented case)  
> Country A puts a 30% tariff on imported glass. The foreign pre-tariff price falls from $50 to $45 per pane. Home glass rises to match the taxed import price. Window makers buy 1,000 panes: 700 home and 300 imported. Country B then taxes A's apples and buys apples from Country C.
>
> 1. A minister says, "Customs collected the money from foreign glass, so foreigners paid it." Calculate the revenue and test the claim.
> 2. How much extra do window makers pay in total, compared with $50 a pane?
> 3. Trace the effects on an apple grower, and on a café in the grower's town.
> 4. Should A's central bank treat this as lasting inflation?

> [!check]- Answer & Why
>
> 1. The tariff is $0.30 \times \$45 = \$13.50$, so revenue is $300 \times \$13.50 = \$4{,}050$. The taxed price is $58.50. Buyers bear $8.50 per imported pane ($2,550 in total) and foreign sellers bear $5 ($1,500). The claim is **mostly wrong**: foreigners bear part, not all.
> 2. $1{,}000 \times \$8.50 = \$8{,}500$. Of this, $2,550 goes to Customs and $700 \times \$8.50 = \$5{,}950$ goes to home glassmakers. Higher window costs can then reach builders and households.
> 3. B's demand shifts from A toward C (**retaliation**, then **trade diversion**). The grower's sales or price fall, income drops, and spending at the café falls. The café owner's lower income can cut spending again.
> 4. Not from the tariff alone. It is mainly a one-time price step. The bank should watch for rising inflation expectations or second-round wage and price increases, while also weighing the lost export demand.

### Retention Anchors

**Core primitives**

- **Tariff:** a tax on imports, paid to Customs by the importer.
- **Retaliation:** a partner's answering tariffs, aimed at goods it chooses.
- **Trade diversion:** purchases move to a different supplier.

**Causal edges**

- Tariff → dearer imports → home rivals can raise prices → buyers pay more, including on untaxed home goods.
- Tariff → higher costs for firms using the good → higher prices, lower output or fewer jobs.
- Retaliation → lost exports → lower incomes → multiplier effects.

**Boundary conditions**

- The importer pays the bill, but the economic burden can be shared. It depends on what happens to pre-tariff prices.
- Protected producers can gain while the country as a whole loses, so always count both.
- Trade diversion shows that reduced trade with one country need not mean more home production.
- Whether tariffs shrink a trade deficit is a separate question. A deficit is not by itself an economic loss.

## Why Trade Pays, and Who Loses

## Why Trade Pays, and Who Loses

### Advance Organizer

The last unit followed a tariff fight. This one asks the question underneath it: **why trade at all, and why would anyone want to stop it?**

You need two earlier ideas:

- **Percent, points, shares:** a share falling from 50% to 35% is a fall of 15 *percentage points*, but a 30 *percent* cut.
- **The 2018–19 tariff war:** the US taxed imports such as steel, and China retaliated with tariffs that hit US exports such as soybeans.

You will add three ideas: **opportunity cost**, **comparative advantage** and the **distributional effects of trade** (how gains and losses are split among people).

> [!question] Entry Prediction  
> Two invented countries each make steel and soybeans. In one day:
>
| One worker can make | Steel (tonnes) **or** | Soybeans (tonnes) |
| --- | --- | --- |
| Arden | 6 | 12 |
| Brisa | 1 | 4 |
>
> Arden is better at both. Can Arden gain by buying anything from Brisa? Commit to yes or no, with one reason.

> [!check]- Answer & Why  
> **Yes. Arden can gain by buying soybeans.** Every Arden worker growing soybeans is a worker not making steel. What matters is how much steel Arden gives up to grow its own soybeans, compared with how much it must pay Brisa for them. The worked example below proves it with numbers.

### Concrete-to-Abstract Model

#### A real episode

China's manufacturing exports shot up after it joined the World Trade Organization (WTO) in 2001. American shoppers got access to more low-cost goods. Many American factory towns that made similar goods lost business, and the losses of jobs and income lasted for years after the import surge levelled off around 2010. [brookings](https://www.brookings.edu/bpea-articles/on-the-persistence-of-the-china-shock)

One event produced both gains and losses. To see why, shrink the world to two countries and two goods.

#### Opportunity cost: what you give up

The **opportunity cost** of something is the best alternative you give up to get it.

An Arden worker spends a day making either 6 steel or 12 soybeans. Choosing 6 steel means giving up 12 soybeans, so each tonne of steel costs 2 tonnes of soybeans.

$$
\text{Opportunity cost of 1 steel} = \frac{\text{soybeans a worker could have grown}}{\text{steel that worker could have made}}
$$

#### Comparative advantage: who gives up less

A country has a **comparative advantage** in a good when its opportunity cost of making that good is *lower* than the other country's.

This differs from simply being more productive (economists call that an *absolute advantage*). Arden can be more productive at both goods, but it **cannot** have the lower opportunity cost in both. The two costs are flips of each other: if steel is cheap to make in terms of soybeans, then soybeans are expensive to make in terms of steel.

So whenever the two countries' opportunity costs differ, each has a comparative advantage in something.

#### The whole chain

```mermaid
flowchart TD
    A["Production table"] --> B["Opportunity cost of each good"]
    B --> C["Lower cost means comparative advantage"]
    C --> D["Each country shifts toward that good"]
    D --> E["Trade at a price between the two costs"]
    E --> F["Both countries can consume more"]
    E --> G["Export good fetches more at home"]
    E --> H["Import good fetches less at home"]
    G --> I["Export producers gain"]
    H --> J["Import-competing producers lose if stuck"]
    H --> K["Buyers of the import gain"]
```

**The rule to keep:** specialize according to *relative* cost, not raw productivity. To **specialize** is to move more workers into one good and trade for the other.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: Arden and Brisa

Each country has 100 workers.

**Step 1: Find the opportunity costs.** This turns "who is better?" into "who gives up less?"

| Country | Cost of 1 steel | Cost of 1 soybean |
| --- | --- | --- |
| Arden | $12/6 = 2$ soybeans | $1/2$ steel |
| Brisa | $4/1 = 4$ soybeans | $1/4$ steel |

**Step 2: Assign the goods.** Arden gives up less to make steel (2 is less than 4). Brisa gives up less to grow soybeans ($1/4$ is less than $1/2$). So Arden leans toward steel and Brisa toward soybeans.

**Step 3: Find a price both will accept.** Arden can turn 1 steel into 2 soybeans by moving its own workers, so it will not sell steel for less than 2. Brisa can make its own steel at a cost of 4 soybeans, so it will not pay more than 4. Pick **3 soybeans per steel**.

**Step 4: Check that both gain.** Without trade, suppose each country splits its workers 50/50. With trade, Brisa puts all 100 into soybeans, and Arden puts 65 into steel and 35 into soybeans. Arden then sells 60 steel for 180 soybeans.

|  | Steel used | Soybeans used |
| --- | --- | --- |
| Arden without trade | 300 | 600 |
| Arden with trade | $390 - 60 = 330$ | $420 + 180 = 600$ |
| Brisa without trade | 50 | 200 |
| Brisa with trade | 60 | $400 - 180 = 220$ |

Arden gets more steel and no fewer soybeans. Brisa gets more of both. The same 200 workers now produce more of each good, because each country has moved work to where less is given up.

#### Now look inside each country

A country does not eat or earn anything; people do. To name the losers, add one realistic assumption: **in the short run, workers, land and machines are stuck in their current industry.** A steelworker cannot become a soybean farmer overnight.

Compare what one day's work can buy, if traded entirely for the other good:

| Worker | Before trade | After trade | Result |
| --- | --- | --- | --- |
| Arden steel | 12 soybeans | 18 soybeans | gains |
| Arden soybeans | 6 steel | 4 steel | **loses** |
| Brisa soybeans | 1 steel | $1\tfrac{1}{3}$ steel | gains |
| Brisa steel | 4 soybeans | 3 soybeans | **loses** |

**Why:** trade makes the imported good cheaper compared with the exported one. People who *sell* the imported good now get less for their work. People who *buy* it get more for their money.

The shift of jobs is also uneven. Arden's soybean share of workers falls from 50% to 35%: 15 percentage points, or a 30% cut in soybean jobs. Brisa's entire steel workforce, half the country's workers, has to move.

If everyone could switch industries instantly and at no cost, nobody in this simple model would end up worse off. The harm comes from the cost and difficulty of switching.

#### Faded practice

> [!question] Complete the analysis  
> Output per worker per day:
>
|  | Machines **or** | Shirts |
| --- | --- | --- |
| Corva | 2 | 10 |
| Dorne | 4 | 12 |
>
> Step 1 is started for you: in Corva, 1 machine costs $10/2 = 5$ shirts.
>
> 1. Find Dorne's cost of 1 machine.
> 2. Who should specialize in what?
> 3. What range of prices (shirts per machine) would both accept?
> 4. Which producers in each country are likely to lose?

> [!check]- Answer & Why
>
> 1. $12/4 = 3$ shirts per machine.
> 2. Dorne leans toward **machines**, since it gives up only 3 shirts against Corva's 5. Corva leans toward **shirts**: 1 shirt costs it $1/5$ of a machine, against $1/3$ in Dorne. Dorne is more productive at both, and this changes nothing.
> 3. **Between 3 and 5 shirts per machine.** Below 3, Dorne does better making its own shirts. Above 5, Corva does better making its own machines.
> 4. **Corva's machine makers** and **Dorne's shirt makers**, because each now competes with cheaper imports. The more trouble they have switching jobs, the larger and longer the loss.

#### Misconception repair

**"A country better at everything has nothing to gain."** Arden was better at both goods and still ended with 30 more tonnes of steel and the same soybeans. Its workers are limited in number, so doing one thing always means not doing another.

**"If the country gains, everyone gains."** Arden gained overall while its soybean workers lost. The China episode shows this can be large and lasting. Researchers found the overall benefit to the US economy was positive but small, yet many local areas appear to have had outright falls in average real income, even when consumer benefits are estimated generously. Many displaced people did not simply move to new jobs; leaving work altogether was a main way of adjusting. [on the persistence of the china shock +2](https://www.brookings.edu/bpea-articles/on-the-persistence-of-the-china-shock)

Winners could in principle compensate losers out of a larger total. **"Could" is not "do."** Whether and how to help is a policy choice.

**"A trade deficit means the country is losing from trade."** Comparative advantage explains *which* goods a country tends to sell and buy. It does not say the two values must be equal in any year. In our example they were equal only because we set it up that way. The current account (trade plus income and transfer flows) equals national saving minus investment. Recall your two long deficits: Australia's largely accompanied high investment, while pre-2010 Greece's reflected very low saving, including government borrowing. Ask what the borrowing funds and whether it can be repaid. The deficit alone does not tell you.

### Exit Check (Production & Transfer)

> [!question] Explain and apply  
> **A. Explain** in two sentences why a country that is more productive at everything can still gain from trade.
>
> **B. Apply.** Note that this table shows **hours needed**, so *lower* means more productive.
>
| Hours to make one unit | 1 car | 1 tonne of wheat |
| --- | --- | --- |
| Elm | 30 | 5 |
| Fen | 80 | 8 |
>
> Who should specialize in what, what price range works, and who is likely to lose?
>
> **C. Twist.** Fen puts a tariff on Elm's cars. Name one group in Fen likely to gain and two that could lose.

> [!check]- Answer & Why  
> **A.** Its workers and resources are limited, so making one good means giving up another. It gains by concentrating where it gives up least and buying the other good for less than it would cost to make at home.
>
> **B.** The cost of 1 car in wheat is the car's hours divided by the wheat's hours. Elm: $30/5 = 6$ tonnes. Fen: $80/8 = 10$ tonnes. **Elm leans toward cars and Fen toward wheat**, even though Elm needs fewer hours for both. A workable price is **between 6 and 10 tonnes of wheat per car**. Likely losers are **Elm's wheat farmers** and **Fen's car workers**, especially those who cannot switch easily.
>
> **C.** **Fen's car makers and car workers** are likely to gain, because imported rivals become more expensive. **Fen's car buyers** can lose through higher prices. **Fen's wheat farmers** can lose if Elm retaliates by taxing wheat. The tariff changes who bears the cost; protecting one group does not show that Fen as a whole gains.

### Retention Anchors

**Core primitives**

- **Opportunity cost:** what you give up.
- **Comparative advantage:** the lower opportunity cost.
- **Distributional effects:** who gains and who loses inside each country.

**Causal edges**

- Different opportunity costs → specialization → both countries *can* consume more.
- More imports → tougher competition for home producers of that good → losses for those who cannot easily move.
- More export sales → gains for export producers. Retaliation puts those gains at risk.

**Boundary conditions**

- If both countries have identical opportunity costs, this model gives no gain from trading.
- The trading price must lie between the two costs, and where it lands decides how the gain is split between countries.
- A production table alone tells you who should specialize. Naming losers also requires knowing who is stuck.
- This is a two-good model. It leaves out many features of real trade, so it shows direction, not the size of gains or losses.

**Next:** *Tariff Transmission* traces how a tariff moves through prices, supply chains and output.

## Tariff Transmission: Prices, Supply Chains, and Output

## Tariff Transmission: Prices, Supply Chains, and Output

### Advance Organizer

In the 2018–19 tariff war, the United States taxed imports such as steel, and trading partners struck back at exports such as soybeans. This unit explains how a **tariff** (a tax on imports) travels from the border to shop shelves, factories and the central bank.

Two earlier ideas do much of the work. **Stagflation**, as in the 1970s oil shocks, means weaker output arriving together with higher inflation. **Inflation expectations** can turn one price jump into a wage–price loop.

The question to solve is this: **who pays, who gains, what happens to output, and what should the central bank do?** The next unit asks why tariffs often fail to shrink the trade deficit.

> [!question] Entry Prediction  
> A country puts a 25% tariff on imported steel and appliance parts. Finished imported washing machines stay untaxed. Before reading on, predict:
>
> 1. Are domestic washer makers helped or hurt?
> 2. If the tariff stays at 25%, will it keep pushing inflation up year after year?

> [!check]- Answer & Why
>
> 1. **Washer makers are hurt.** Their parts cost more, while their imported rivals' washers do not. Steel and parts *producers* at home may gain.
> 2. **Not by itself.** A one-time tax increase mainly lifts the *level* of prices. That can take many months, but inflation need not stay higher afterwards. The exceptions come later in this unit.

---

### Intuition to Formalism

#### Concrete: inside one "home-made" washer

Imagine a washer assembled at home. The numbers are invented to show the mechanism.

<!-- tapestry-visual:start id=ch07.it03.v1 -->
> [!info]- Visual Pending (`ch07.it03.v1` — failed)
> *A washer can be assembled at home and still carry import taxes inside it.*
> Run `loom weave visuals econ_02_money_macro_cycles_global_trade` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch07.it03.v1 -->

The **imported motor, control board and steel drum** together cost $200. The **domestic cabinet, assembly labor** and other home costs add $300. The maker sells the washer for $550, so it keeps $50.

A 25% tariff hits the three imported parts. Suppose foreign suppliers do not cut their prices. The parts now cost $250, total cost becomes $550, and the $50 margin disappears.

This is the **imported-input cost channel**: a tariff on something firms use in production (an *input*) raises the cost of making goods at home.

#### Worked Example 1: which tariff was it?

Now add an imported finished washer that competes at $550. Compare a 25% tariff on parts with a 20% tariff on finished washers. To keep it simple, ignore shop markups and assume foreign sellers absorb none of either tariff.

| Per washer | No tariff | Parts only | Finished washers only | Both |
| --- | --- | --- | --- | --- |
| Home maker's cost | $500 | $550 | $500 | $550 |
| Imported rival's price | $550 | $550 | $660 | $660 |
| Home maker's price (assumed) | $550 | $550 | $600 | $600 |
| Home maker's margin | $50 | $0 | $100 | $50 |

**Step by step, and why:**

1. **Parts only:** cost rises by $\$200 \times 0.25 = \$50$. The rival is still at $550, so raising the price would lose customers. The maker is squeezed and has reason to produce less.
2. **Finished washers only:** the rival rises to $\$550 \times 1.20 = \$660$. The home maker can charge more and still be cheaper. This is protection.
3. **Both:** the margin is back to $50, so the maker earns no more per washer than at the start. Buyers, however, pay $600 instead of $550.

#### Real evidence

After broad US washer tariffs in 2018, one study estimated that washer prices rose by nearly 12 percent, and dryers, which were not taxed, rose by an equivalent amount. Washers and dryers are often sold as a pair. The authors estimated about 1,800 additional jobs, at an annual consumer cost of around $815,000 per job. [nber](https://www.nber.org/papers/w25767.ack)[aeaweb](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)

---

#### Representational: from border to central bank

```mermaid
flowchart TD
    T[Tariff imposed] --> P[Imports cost more including tax]
    P --> D[Imported consumer goods dearer]
    P --> I[Imported-input cost channel]
    P --> R[Home rivals gain pricing room]
    I --> S[Short-run aggregate supply shifts left]
    D --> H[Household purchasing power falls]
    T --> X[Possible retaliation]
    X --> E[Export demand falls]
    D --> L[Price level rises]
    S --> L
    R --> L
    R --> G[Protected firms may expand]
    S --> Y[Total output tends to fall]
    H --> Y
    E --> Y
    G -. partly offsets .-> Y
    L --> C{Central bank dilemma}
    Y --> C
```

Weaker demand (from lost purchasing power and exports) can restrain some of the price rise. The tariff also raises government revenue, and what the government does with that money changes how much total spending falls.

#### Abstract: two measuring tools

**1. Tariff pass-through** is the share of a tariff that shows up in a price someone pays. At the border, starting from no tariff:

$$
\text{pass-through}=\frac{\%\text{ rise in import price including tariff}}{\text{tariff rate}}
$$

Take a 25% tariff where the foreign exporter cuts its own price by 4%. The buyer pays $0.96 \times 1.25 = 1.20$ times the old price. Pass-through is $20/25 = 80\%$.

Always ask **which price**. A shop price also includes transport, rent and the retailer's markup. If a $100 shop price is $50 of imported good plus $50 of those costs, a 10\% rise at the border adds $5. The shelf price rises 5%, provided the other $50 is unchanged.

**2. Terms of trade** measure how much a country's exports can buy in imports:

$$
\text{terms of trade}=\frac{\text{export price index}}{\text{import price index, before tariff}}\times 100
$$

A higher number is an improvement. Both indexes start at 100. In the example above, the exporter's 4% price cut gives $100/96 \times 100 \approx 104.2$. If retaliation then forces home exporters to cut their prices 5%, the result is $95/96 \times 100 \approx 99.0$.

The terms of trade are a ratio of **prices**. The trade balance is export **value** minus import **value**. Keep them separate.

**Invariant rule:** follow the tax into (a) the price paid, (b) the costs of firms that use the good, (c) the sales of rivals and exporters, and only then (d) total output, inflation and policy.

---

### First-Principles Mechanism & Misconceptions

#### Why prices and output move

A firm facing a higher input cost can raise its price, accept a smaller margin, find another supplier, or produce less. Switching suppliers takes time and may still cost more than before. Across many firms, this acts like an adverse supply shock.

Foreign exporters can absorb part of the tariff by cutting prices. A large buyer with other sources of supply has more power to make them do so. This should not be assumed. New York Fed economists and a coauthor found that for the 2025 US tariffs, nearly 90 percent were passed through to U.S. import prices. [libertystreeteconomics.newyorkfed.org](https://libertystreeteconomics.newyorkfed.org/2026/10/how-fast-do-tariffs-pass-through-into-consumer-prices/?ftag=YHFa5b931b)

#### Misconception 1: "Input tariffs help all domestic manufacturers"

- **Predict:** A steel tariff protects "manufacturing", so manufacturing employment should rise.
- **Refute:** Steel is one firm's product and another firm's input. A study of 2018–19 found that US manufacturing industries more exposed to tariffs saw relative falls in employment, as a positive effect from import protection is offset by larger negative effects from rising input costs and retaliatory tariffs. [ec.europa.eu](https://ec.europa.eu/newsroom/trade/redirection/item/877522)
- **Repair:** Sort each firm three ways. Does it **sell** the taxed good, **buy** it as an input, or **export** into a market that may retaliate? One firm can fall into several groups.

#### Misconception 2: "A tariff causes ever-rising inflation"

- **Predict:** The tax stays in place, so inflation stays high.
- **Refute:** A **level** is how high prices are. **Inflation** is how fast that level is rising. An unchanged tariff is not a new increase every year.

**Worked Example 2.** Underlying inflation is 2%. Tariffed imported goods are 8% of the consumer basket and their shop prices rise 10%. Home-made goods using tariffed inputs are 20% of the basket and rise 2%.

1. Direct effect: $0.08 \times 10\% = 0.8$ percentage points.
2. Input-cost effect: $0.20 \times 2\% = 0.4$ percentage points.
3. Total: the price level ends up about 1.2% higher than it would have been.
4. If it all arrives in year 1 with no further effects, inflation is about 3.2% that year, then 2% again.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" role="img" aria-label="Price level stays higher after a one-time tariff while inflation returns to two percent" style="width:100%;max-width:640px;font-family:sans-serif">  
<title>One-time tariff: price level versus inflation (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<text x="50" y="22" font-size="13" fill="`#111111`">Price level (index, svg_diagram)</text>  
<line x1="50" y1="220" x2="300" y2="220" stroke="`#444444`" />  
<line x1="50" y1="40" x2="50" y2="220" stroke="`#444444`" />  
<polyline points="50,220 130,175 210,129 290,82" fill="none" stroke="`#666666`" stroke-width="2" stroke-dasharray="6 4" />  
<polyline points="50,220 130,148 210,101 290,54" fill="none" stroke="`#c2410c`" stroke-width="3" />  
<text x="232" y="56" font-size="11" fill="`#c2410c`">with tariff</text>  
<text x="235" y="132" font-size="11" fill="`#555555`">no tariff</text>  
<text x="18" y="224" font-size="11" fill="`#111111`">100</text>  
<text x="46" y="237" font-size="11" fill="`#111111`">0</text>  
<text x="126" y="237" font-size="11" fill="`#111111`">1</text>  
<text x="206" y="237" font-size="11" fill="`#111111`">2</text>  
<text x="286" y="237" font-size="11" fill="`#111111`">3</text>  
<text x="150" y="255" font-size="11" fill="`#111111`">Year</text>  
<text x="380" y="22" font-size="13" fill="`#111111`">Inflation rate, with tariff</text>  
<line x1="380" y1="220" x2="620" y2="220" stroke="`#444444`" />  
<rect x="400" y="76" width="40" height="144" fill="`#c2410c`" />  
<rect x="480" y="130" width="40" height="90" fill="`#94a3b8`" />  
<rect x="560" y="130" width="40" height="90" fill="`#94a3b8`" />  
<line x1="380" y1="130" x2="620" y2="130" stroke="`#111111`" stroke-dasharray="6 4" />  
<text x="405" y="70" font-size="12" fill="`#111111`">3.2%</text>  
<text x="485" y="122" font-size="12" fill="`#111111`">2.0%</text>  
<text x="565" y="122" font-size="12" fill="`#111111`">2.0%</text>  
<text x="398" y="237" font-size="11" fill="`#111111`">Year 1</text>  
<text x="478" y="237" font-size="11" fill="`#111111`">Year 2</text>  
<text x="558" y="237" font-size="11" fill="`#111111`">Year 3</text>  
</svg>

The price gap remains, but the extra inflation ends.

- **Repair:** "One-time" does not mean "instant". The New York Fed study found that effects through home-produced goods adjust over six to twelve months as higher costs move through the supply chain. It estimated that tariffs added 2.9 percentage points to goods inflation at the February 2026 peak, fading to around zero by August 2026. That covers non-oil goods only, and a tariff cut in early 2026 helped the fade. [libertystreeteconomics.newyorkfed.org](https://libertystreeteconomics.newyorkfed.org/2026/10/how-fast-do-tariffs-pass-through-into-consumer-prices/?ftag=YHFa5b931b)

**Boundary conditions.** Inflation can stay high if tariffs keep rising, or if workers and firms build the first jump into later wages and prices while total spending keeps growing. Spending growth depends partly on the central bank. Banks create deposits when they lend, so a higher policy rate that slows borrowing also slows the creation of new money.

---

#### The central bank's dilemma

A broad tariff can push prices up and output down at once. One policy rate cannot fully fix both.

| Choice | Helps | Risks |
| --- | --- | --- |
| Raise the rate | Restrains second-round inflation | Deeper output and job losses |
| Cut the rate | Supports output | Expectations may drift upward |
| Hold and "look through" | Avoids reacting to a one-time jump | Costly if the jump spreads into wages |

The case for holding is strongest when expectations are anchored, the tariff is a one-time step and demand is not overheating. In March 2026 the Federal Reserve left interest rates unchanged while waiting for one-time tariff price increases to work through. By July, three voting members voted instead to raise the benchmark interest rate by 25 basis points (0.25 percentage points). War-related oil costs were also in play, so this disagreement was not about tariffs alone. [washingtontimes](https://www.washingtontimes.com/news/2026/mar/18/fed-keeps-interest-rates-steady-says-impact-middle-east-war-uncertain/)[kbra](https://www.kbra.com/analytics/products/kfi/insights/federal-reserve-holds-rates-steady-despite-tariff-pressures)

---

### Contrasting Cases

| Case | First thing that changes | Who may gain | Who tends to lose |
| --- | --- | --- | --- |
| Tariff on finished washers | Imported rivals become dearer | Home washer makers | Washer buyers |
| Tariff on steel | An input becomes dearer | Home steel makers | Steel users and their buyers |
| Foreign retaliation on soybeans | Export demand or price falls | Competing foreign growers | Home soybean farmers |
| **Non-example:** world oil price surge | An imported input becomes dearer, with no new tariff | Oil exporters | Oil users |

The oil surge and the steel tariff can both raise costs. The difference is where the extra money goes. Tariff revenue goes to the home government, while a higher world oil price sends more money to foreign sellers and worsens an oil importer's terms of trade.

#### Faded Example: now you finish it

> [!question] The bicycle assembler  
> An assembler sells a bicycle for $330. Each uses a $120 imported frame and $180 of home costs. A 10% tariff hits frames, with full pass-through. Imported finished bicycles are untaxed.
>
> - **Step 1 (done):** new cost is $\$132 + \$180 = \$312$.
> - **Step 2:** what is the margin at the old selling price?
> - **Step 3:** what price restores the old margin, and what percent rise is that?
> - **Step 4:** what is the likely effect on the assembler's output?

> [!check]- Answer & Why
>
> - **Step 2:** $\$330 - \$312 = \$18$, down from $30. The higher frame cost comes straight out of the margin.
> - **Step 3:** $342, a rise of $12/330 \approx 3.6\%$. The price rise is less than 10% because only the frame is taxed.
> - **Step 4:** output is likely to fall. Charging $342 loses sales to untaxed imported bicycles, and holding at $330 makes production less rewarding.

---

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Explain, link by link, how a tariff on an imported input can raise inflation and lower output.

> [!check]- Answer & Why  
> The tariff raises the input's price including tax. Producers' costs rise, so at any selling price they are willing to supply less. Short-run aggregate supply shifts left, which raises the price level and lowers output. Inflation is higher while prices move to the new level. It persists only if something keeps pushing, such as further tariffs or a wage–price loop supported by growing spending.

> [!question] 2. Discrimination  
> A 20% tariff is imposed where there was none. The foreign exporter cuts its price by 8%. Find border pass-through and the new terms of trade (both indexes started at 100, and export prices do not change). Does this tell you the shop price or the trade balance?

> [!check]- Answer & Why  
> The buyer pays $0.92 \times 1.20 = 1.104$, a 10.4% rise. Pass-through is $10.4/20 = 52\%$. Terms of trade are $100/92 \times 100 \approx 108.7$, an improvement.
>
> It tells you neither of the other two. The shop price depends on retail costs and markups, and the trade balance depends on quantities as well as prices. A terms-of-trade gain also does not show that the whole country is better off, because retaliation and lost purchases still matter.

> [!question] 3. Novel transfer  
> A country recently had 15% inflation, and people doubt it will stay low. Its factories import most components. It imposes a 20% tariff on all imports, and a partner retaliates against its main export. Predict prices and output, then say how the central bank's problem differs from that in a low-inflation country with anchored expectations.

> [!check]- Answer & Why  
> Consumer prices rise directly through imported goods and indirectly through components. Output tends to fall because costs rise, households can buy less and export demand drops. Protected firms that use few imports may still expand.
>
> Because expectations are not anchored, the price jump is more likely to feed into wages and later prices. Looking through it is therefore riskier. There is a stronger case for tightening, at the price of an even larger short-run output loss. The size of each effect depends on pass-through, available substitutes, what happens to the revenue and how exporters respond.

> [!question] 4. Spiral link: read a central-bank decision  
> A hypothetical statement says: "We hold the policy rate at 4%. Tariffs have raised goods prices, which we expect to be a one-time increase. Longer-term expectations remain anchored, though activity has slowed. We will act if wage growth or expectations rise materially."
>
> Identify the shock, the bank's bet, the trade-off and what would change its decision.

> [!check]- Answer & Why
>
> - **Shock:** a tariff that raises costs and prices while activity slows.
> - **Bet:** the price level will step up without creating persistent inflation, so the bank looks through it.
> - **Trade-off:** raising the rate would deepen the slowdown, while cutting it could endanger anchored expectations.
> - **Trigger:** faster wage growth or rising expectations would signal second-round effects and strengthen the case for a higher rate. The last sentence is forward guidance that depends on conditions, not a promise to hold.

---

### Retention Anchors

**Primitives**

- **Tariff pass-through:** how much of the tax appears in a price. Name the stage: border, factory or shop.
- **Imported-input cost channel:** taxed inputs make home production dearer.
- **Terms of trade:** export prices relative to import prices before tariff.

**Causal edges**

- Input tariff → higher costs → less supply, higher prices.
- Finished-good tariff → dearer imported rivals → room for home sellers to expand or raise prices.
- Retaliation → weaker export demand or prices → lower export-sector income.
- One-time tariff → higher price level → temporary extra inflation, unless second-round effects or new increases follow.

**Refuted misconceptions**

- "Input tariffs help all manufacturers": they can help the input's producers while squeezing its users.
- "Tariffs mean ever-rising inflation": a higher price level is different from permanently faster price growth.

Sources:

- [AEA: The spillover effects of trade wars](https://www.aeaweb.org/research/washing-machines-2018-tariffs-effect)
- [Flaaen, Hortaçsu and Tintelnot, washing machine study (NBER)](https://www.nber.org/papers/w25767.ack)
- [European Commission summary of Flaaen and Pierce on 2018–19 tariffs](https://ec.europa.eu/newsroom/trade/redirection/item/877522)
- [New York Fed: How Fast Do Tariffs Pass Through into Consumer Prices?](https://libertystreeteconomics.newyorkfed.org/2026/10/how-fast-do-tariffs-pass-through-into-consumer-prices/)
- [Washington Times: Fed holds rates, March 2026](https://www.washingtontimes.com/news/2026/mar/18/fed-keeps-interest-rates-steady-says-impact-middle-east-war-uncertain/)
- [KBRA: Federal Reserve holds rates, July 2026](https://www.kbra.com/analytics/products/kfi/insights/federal-reserve-holds-rates-steady-despite-tariff-pressures)

## Why Tariffs Often Miss the Trade Deficit

## Why Tariffs Often Miss the Trade Deficit

### Advance Organizer

**Where this fits.** The 2018–19 tariff war showed tariffs and retaliation hitting particular goods such as steel and soybeans. This unit asks a bigger question: **did the country's total trade gap change?**

Three earlier ideas do the work:

- **Saving, investment and the external balance:** a country that invests more than it saves fills the gap with funds from abroad.
- **Real exchange rates and pass-through:** currency moves and tariffs can both change what imports cost buyers, but not always one for one.
- **The 2018–19 tariff war:** a tariff is a tax on imports, and the targeted partner may retaliate.

**The problem this solves.** A government says, "Our deficit with Country X is huge, so a tariff on X will shrink our deficit." You need to judge that claim without waiting years for the data.

Two new terms:

- A **bilateral balance** is exports minus imports with **one** partner. The **overall balance** is exports minus imports with **all partners added together**.
- An **exchange-rate offset** is a currency movement that cancels part of what a tariff was meant to do.

A negative balance is a **deficit**. A positive one is a **surplus**.

> [!question] Entry Prediction  
> In 2025 the United States raised tariffs sharply, especially on China. Its goods deficit with China fell by about $93 billion. What do you think happened to its goods deficit with **all countries combined**?
>
> A. It fell by about $93 billion.  
> B. It fell, but by much less.  
> C. It did not fall.
>
> Commit to one, and write down why.

> [!check]- Answer & Why  
> **C.** The all-country goods deficit rose. Purchases can move from one supplier to another, and the country's overall gap between saving and investment need not close just because one supplier became more expensive.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Two real episodes

**2019.** The U.S. goods deficit with China fell $73.9 billion to $345.6 billion, while the overall goods-and-services deficit fell only $10.9 billion. Deficits grew with Mexico and Vietnam. [bea](https://bea.gov/index.ph%70/news/2020/us-international-trade-goods-and-services-december-2019)[usitc](https://www.usitc.gov/research_and_analysis/trade_shifts_2019/us.htm)

**2025.** The China deficit fell $93.4 billion to $202.1 billion, yet the total goods deficit rose $25.5 billion. The deficit with Vietnam alone rose $54.7 billion. [bea](https://www.bea.gov/news/2026/us-international-trade-goods-and-services-december-and-annual-2025)[census](https://www.census.gov/foreign-trade/Press-Release/ft900/ft900_2512.pdf)

| Change in deficit ($ billions) | 2018 to 2019 | 2024 to 2025 |
| --- | --- | --- |
| Goods, China only | 73.9 smaller | 93.4 smaller |
| Goods, all partners | 21.1 smaller | 25.5 **larger** |
| Goods and services, all partners | 10.9 smaller | 2.1 smaller |

These are figures as first published, and country and total figures use slightly different counting rules. They are also **not controlled experiments**. Oil trade helped drive the 2019 change. In 2025, firms rushed imports in ahead of tariffs, so single months swung widely. [census](https://census.gov/library/stories/2020/02/new-annual-data-show-first-trade-deficit-decrease-since-2013.html)

#### Step 2: A small model you can add up

Home trades with three partners. Its government puts a tariff on Alba only.

| Partner | Balance before | Balance after | Change |
| --- | --- | --- | --- |
| Alba (tariffed) | −30 | −10 | 20 better |
| Borin | −15 | −30 | 15 worse |
| Cresta | −5 | −10 | 5 worse |
| **Total** | **−50** | **−50** | **0** |

Home now buys some goods from Borin and Cresta that it used to buy from Alba. This is **trade diversion**. Picture it as a squeezed balloon.

<!-- tapestry-visual:start id=ch07.it04.v1 -->
> [!info]- Visual Pending (`ch07.it04.v1` — failed)
> *Squeezing one bulge moves the air. Only the valve changes how much air there is.*
> Run `loom weave visuals econ_02_money_macro_cycles_global_trade` to retry rendering. (Visual render timed out after 240.0s)
<!-- tapestry-visual:end id=ch07.it04.v1 -->

**How the picture maps.** The *tariff squeezes Alba*; *Borin and Cresta swell*. The *air* is the *saving–investment gap*, and the *valve* is any change in *saving or investment*.

**Where it breaks.** A balloon shifts its air instantly and completely. Real buyers switch slowly and partly. A tariff can also nudge the valve itself, and total imports and exports can both shrink even when the gap between them stays the same.

#### Step 3: The invariant rule

To keep the arithmetic clean, assume Home receives no net income or gifts from abroad. Then its trade balance equals its current account:

$$
\text{Total trade balance} = S - I
$$

$S$ is **national saving** (private saving plus government saving) and $I$ is **investment** (spending on factories, equipment, buildings and inventories). It is also true that:

$$
\text{Total trade balance} = B_{\text{Alba}} + B_{\text{Borin}} + B_{\text{Cresta}}
$$

So the prediction rule is:

> **A tariff changes the total balance only to the extent that it changes $S - I$. Otherwise it mainly changes who Home trades with and how much it trades.**

### First-Principles Mechanism & Misconceptions

#### Why the total resists

A deficit means Home is using more goods and services than it produces, paid for by borrowing from abroad or selling assets. A tariff makes some imports dearer. That alone does not tell Home to spend less **relative to its income**.

#### The exchange-rate offset

```mermaid
flowchart TD
    A["Home taxes some imports"] --> B["Buyers purchase fewer of them"]
    B --> C["Less demand for foreign currency"]
    C --> D["Home currency tends to appreciate"]
    D --> E["Other imports look cheaper at home"]
    D --> F["Home exports look dearer abroad"]
    E --> G["Part of the trade gap returns"]
    F --> G
    H["Saving minus investment unchanged"] --> I["Total balance stays put"]
    G --> I
```

The offset can also appear as the **partner's** currency weakening. China's renminbi fell 7.0 percent against the dollar in 2018–19. One study estimates that tariffs explain about two thirds of the renminbi's broad depreciation, but at most one fifth of the dollar's appreciation. [econ2.jhu.edu](http://www.econ2.jhu.edu/People/Jeanne/JeanneSon_JIMF2024.pdf)[papers.ssrn.com](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3670489)

The offset is a **tendency, not a guarantee**:

- Currencies also move with interest rates and expectations. The dollar weakened in 2025 even as U.S. tariffs rose.
- When trade is priced in dollars, a partner's weaker currency may not lower the dollar price much. This limits the cushioning from exchange rates. [dallasfed](https://www.dallasfed.org/research/economics/2025/0904)
- Without a currency move, $S - I$ still has to match the trade balance. The adjustment then runs through prices, incomes, saving or investment.

#### Worked example: when the total does move

Home saves 200 and invests 250.

1. **Find the starting balance.** $200 - 250 = -50$. This is the gap to be explained.
2. **Add the tariff.** The government collects 20 and uses all of it to borrow less. *Why it matters:* government saving rises by 20.
3. **Check the households.** They pay higher prices and save 12 less. *Why it matters:* private losses can cancel part of the government's extra saving.
4. **Recalculate saving.** $200 + 20 - 12 = 208$. Investment stays at 250.
5. **Find the new total.** $208 - 250 = -42$. The deficit shrinks by **8**, not 20.
6. **Check the partners.** If the Alba deficit fell from 30 to 10, the others must now total $42 - 10 = 32$, up from 20.

#### Faded example: your turn

> [!question] Complete the steps  
> Home saves 300 and invests 360. Its Alba balance is −40 and its balance with everyone else is −20. After a tariff on Alba:
>
> - government saving rises by 15;
> - private saving falls by 5;
> - investment falls by 4 because firms are unsure what comes next;
> - the Alba balance becomes −15.
>
> Find the new total and the new balance with everyone else. Is all of the improvement good news?

> [!check]- Answer & Why  
> Saving is $300 + 15 - 5 = 310$. Investment is $360 - 4 = 356$. The new total is $310 - 356 = -46$, an improvement of 14.
>
> Everyone else is $-46 - (-15) = -31$, which is 11 worse than before.
>
> Of the improvement, 4 came from **less investment**. The deficit looks better, but Home is building less for the future.

#### How strong is the rule?

"Often miss" does not mean "never move". A Dallas Fed review concludes that moderate tariffs do not meaningfully reduce trade deficits. Theoretical work by Costinot and Werning argues that, outside special cases, tariffs do affect imbalances and are likely to reduce them. A 2026 Brookings draft treats the effect on the 2025 U.S. deficit as still uncertain. [Are trade deficits good or bad, and can tariffs reduce them? - Dallasfed.org +2](https://www.dallasfed.org/research/economics/2025/0904)

So treat "the total is unchanged" as your **starting point**, then look for a specific reason why saving or investment would change. The size of that change is the disputed part.

#### Misconceptions: predict, refute, repair

> [!question] Predict 1  
> "If our deficit with Alba falls by 20, our total deficit falls by 20." Always true?

> [!check]- Answer & Why  
> **Refute:** In the three-partner table, the Alba deficit fell by 20 and the total did not move.
>
> **Repair:** The statement holds only if every other balance stays fixed. Buyers switching suppliers, currency moves and retaliation all change other balances.

> [!question] Predict 2  
> Home sells 10 of wheat to Cresta, Cresta sells 10 of machines to Borin, and Borin sells 10 of phones to Home. There is no other trade. Who has a bilateral deficit, and who is cheating?

> [!check]- Answer & Why  
> **Refute:** Home has a deficit with Borin, Borin with Cresta, and Cresta with Home. Every country's **overall** balance is zero. Nothing here shows cheating.
>
> **Repair:** Bilateral gaps arise naturally when countries specialize. Unfair practices may still exist, but showing them requires direct evidence about the practice, not just the size of a gap.

> [!question] Predict 3  
> Does a deficit of 50 mean Home lost 50?

> [!check]- Answer & Why  
> **Refute:** Home received goods and services, and gave foreigners loans or assets in exchange.
>
> **Repair:** Whether this turns out well depends on what the funds support and whether the obligations can be met. Productive investment differs from spending that leaves debt and no added earning power.

### Contrasting Cases

| Case | What happens to partners | What happens to $S - I$ | Total deficit |
| --- | --- | --- | --- |
| **A.** Tariff on Alba, saving and investment unchanged | Trade shifts away from Alba | Unchanged | Unchanged |
| **B.** Tariff revenue reduces government borrowing, private saving falls less | Trade shifts, total gap narrows | Rises | Smaller |
| **C.** Tariff plus an investment boom | Alba gap can shrink while others grow | Falls | Larger |
| **Non-example:** no tariff, recession cuts investment more than saving | Imports fall broadly | Rises | Smaller, but the economy is worse off |

The non-example matters because a smaller deficit is not proof that trade policy worked, or that people are better off.

**Peg contrast.** Under a floating rate, a tariff can push Home's currency up. Under a **peg**, the central bank holds the rate fixed, so that offset is blocked at first. The identity $\text{balance} = S - I$ still applies.

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Mechanism recall  
> Explain in three links how a tariff can cause an exchange-rate offset.

> [!check]- Answer & Why  
> Fewer tariffed imports mean less demand for foreign currency. The home currency tends to appreciate. Exports then look dearer abroad and other imports cheaper at home, which brings back part of the gap. The link is weaker when other forces move the currency.

> [!question] 2. Discrimination  
> Which claim needs more evidence: "The tariff reduced our deficit with Alba" or "The tariff reduced our deficit"? What would you check?

> [!check]- Answer & Why  
> The second is a claim about **all partners**. Check the total balance, then what happened to saving and investment. Also rule out other causes such as a recession, oil prices or imports rushed in early. Even the first claim needs care about cause.

> [!question] 3. Novel transfer  
> Meru has a balance of −50 with Kato and −30 with all others. It taxes imports from Kato. The government spends all the new revenue, and private saving and investment do not change. The Kato balance improves to −20. Predict the total, the balance with others and the pressure on Meru's floating currency.

> [!check]- Answer & Why  
> The total stays at **−80** because $S - I$ did not change. The balance with others becomes $-80 - (-20) = -60$. Meru's currency would **tend to appreciate**, other things equal. That is one route by which the other balances worsen.

> [!question] 4. Spiral link: Black Wednesday  
> In 1992 Britain was defending a minimum value for the pound against the German mark. Now suppose a country with a peg imposes a tariff, creating pressure for its currency to **rise**. What must its central bank do, and how is this different from Britain's problem?

> [!check]- Answer & Why  
> It must **sell its own currency and buy foreign currency**, adding to reserves. It can create its own currency, although doing so can raise money growth and inflation.
>
> Britain faced pressure for the pound to **fall**. It had to buy pounds using limited reserves and raise interest rates, then left the exchange-rate arrangement. This is the **defense asymmetry**.

### Retention Anchors

**Primitives**

- Bilateral balance: one partner.
- Overall balance: all partners added together.
- Exchange-rate offset: a currency move that cancels part of a tariff's effect.

**Causal edges**

- Tariff on one partner → purchases move toward other suppliers.
- Fewer imports → home currency tends to rise → part of the gap returns.
- Change in $S - I$ → change in the total balance (with no net income or gifts from abroad).

**Refuted**

- A smaller bilateral deficit does **not** guarantee an equally smaller total deficit.
- A bilateral deficit alone does **not** show cheating.
- A trade deficit is **not** automatically a loss.

**The question to ask of any tariff claim:** *What changes saving or investment?*

## India at the WTO: Testing a Balance-of-Payments Defense

## India at the WTO: Testing a Balance-of-Payments Defense

### Advance Organizer

You have seen what tariffs do to prices, producers and trading partners. In the 2018–19 tariff war, steel tariffs drew retaliation against goods such as soybeans. You have also seen Sri Lanka in 2022, where foreign exchange ran short and essential imports could no longer be paid for.

This unit asks a legal question with a macroeconomic core: **when may a country limit imports to protect its balance of payments, and who can make it stop?** By the end you should be able to run three checks on any import restriction:

1. **Rule:** which promise does it touch?
2. **Evidence:** do the reserve figures support the excuse?
3. **Enforcement:** what can a ruling actually make happen?

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| WTO (World Trade Organization) | An organization whose member governments have agreed to a common set of trade rules |
| GATT | The General Agreement on Tariffs and Trade, the WTO's main rulebook for goods |
| Tariff line | One product category in a country's list of import taxes |
| Quantitative restriction | A limit on *how much* may be imported, such as a quota (fixed maximum) or a permit that can be refused |
| IMF (International Monetary Fund) | An international institution that, among other things, monitors countries' reserves and balance of payments |

> [!question] Entry Prediction  
> In 1997, India limits imports across thousands of product categories and says its balance of payments requires this. India imports more goods than it exports. Its foreign-exchange reserves have risen sharply over the previous 20 months.
>
> Which fact will matter most: **(a)** the trade deficit, **(b)** the condition of the reserves, or **(c)** India's status as a developing country? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **(b).** Developing-country status opens the door to a particular exception, but does not satisfy it. The exception then asks about reserves: are they falling seriously, under threat, or too low? A trade deficit alone answers none of these, because money arriving through loans and investment can more than pay for it.

---

### Concrete-to-Abstract Model

#### Two Indian moments

**1991: a real emergency.** India's foreign currency assets fell from US$3.1 billion in August 1990 to US$975 million in July 1991. A country in this position may be unable to pay for essential imports or meet its foreign debts. [website.rbi.org.in](https://website.rbi.org.in/documents/87730/30842423/51018.pdf)

**1997: a different country.** By 21 November, reserves were US$25.1 billion, while the IMF put an adequate level at US$16 billion. Yet India still restricted imports on 2,714 tariff lines, citing its balance of payments. [jusmundi](https://jusmundi.com/en/document/decision/en-india-quantitative-restrictions-on-imports-of-agricultural-textile-and-industrial-products-report-of-the-panel-tuesday-6th-april-1999)[wto](https://www.wto.org/English/Tratop_E/dispu_e/90abr.pdf)

The ledger you learned earlier explains how reserves can rise while goods imports exceed goods exports. Leaving aside changes in the market value of the reserves themselves:

$$
\text{change in reserves} \approx \text{current-account balance} + \text{net financial inflows}
$$

India's current account was in deficit in 1996–97, but financial inflows were larger than that deficit, so reserves grew.

#### Rule family 1: the everyday promises

**Tariff binding.** A member promises a *maximum* tariff, called the **bound rate**, for each tariff line it lists. The rate it actually charges, the **applied rate**, may be lower. Raising a tariff is not automatically illegal.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 225" width="100%" style="max-width:420px" role="img" aria-label="Three tariff bars compared with a 40 percent bound ceiling">  
<title>Bound ceiling and applied tariffs (svg_diagram)</title>  
<text x="180" y="14" text-anchor="middle" font-size="12" fill="currentColor">Bound ceiling vs. applied tariff (svg_diagram)</text>  
<line x1="20" y1="180" x2="340" y2="180" stroke="currentColor" />  
<rect x="40" y="150" width="60" height="30" fill="currentColor" fill-opacity="0.3" stroke="currentColor" />  
<rect x="150" y="105" width="60" height="75" fill="currentColor" fill-opacity="0.3" stroke="currentColor" />  
<rect x="260" y="60" width="60" height="120" fill="currentColor" fill-opacity="0.3" stroke="currentColor" />  
<rect x="260" y="30" width="60" height="30" fill="currentColor" fill-opacity="0.8" stroke="currentColor" />  
<line x1="20" y1="60" x2="340" y2="60" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="24" y="53" font-size="12" fill="currentColor">Bound rate: 40%</text>  
<text x="70" y="197" text-anchor="middle" font-size="11" fill="currentColor">Applied 10%</text>  
<text x="180" y="197" text-anchor="middle" font-size="11" fill="currentColor">Raised to 25%</text>  
<text x="290" y="197" text-anchor="middle" font-size="11" fill="currentColor">Raised to 50%</text>  
<text x="180" y="214" text-anchor="middle" font-size="11" fill="currentColor">within promise</text>  
<text x="290" y="214" text-anchor="middle" font-size="11" fill="currentColor">breaks promise</text>  
</svg>

**Most-favored-nation (MFN) rule.** The best tariff treatment given to any country's product must generally be given to the like product from every member. Despite its name, it is a rule of *equal treatment*. There are listed exceptions, such as free-trade agreements.

**Quantity limits.** GATT generally bans quantitative restrictions. India's import limits touched this ban.

#### Rule family 2: the balance-of-payments exception

GATT **Article XVIII, Section B** lets a qualifying developing member restrict imports to:

- prevent or stop a **serious decline** in reserves, or
- raise **inadequate** reserves at a reasonable pace.

The restriction has strings attached:

- It must be **no larger than necessary**.
- It must be **relaxed as conditions improve** and removed when no longer justified.
- A supplementary note says a country need not remove it if removal would soon bring the trouble back.

Developed members have a separate, stricter provision.

The WTO does not have to guess at the reserve figures. GATT Article XV:2 calls for consultation with the IMF and acceptance of its statistical findings on reserves and the balance of payments. [wto](https://www.wto.org/English/Tratop_E/dispu_e/90abr.pdf)

```mermaid
flowchart TD
    A["Import restriction"] --> B{"What does it do?"}
    B -->|"Tariff within bound rate, equal for all"| C["No breach of these two promises"]
    B -->|"Treats members differently"| M["MFN problem"]
    B -->|"Quota, or tariff above bound rate"| D{"Balance-of-payments defense claimed?"}
    D -->|"No"| X["Breach, unless another exception applies"]
    D -->|"Yes"| E{"Reserves seriously falling, threatened, or inadequate?"}
    E -->|"Yes"| F["Allowed only as far as necessary"]
    E -->|"No"| G{"Would removal soon bring that trouble back?"}
    G -->|"Clearly yes"| H["May be kept for now"]
    G -->|"No"| X
```

For tariffs above the bound rate, a 1994 add-on agreement allows certain balance-of-payments charges that work through price, and asks members to prefer these over quotas.

**Invariant:** *the exception tests the reserve position, not whether imports exceed exports.*

#### Rule family 3: dispute settlement and its limits

A complaining government first holds talks with the other side. If these fail, a **panel** (usually three experts) rules. Historically, either side could appeal to the standing **Appellate Body**. The **Dispute Settlement Body**, made up of all members, then adopts the result. Adoption happens unless every member present agrees to block it, so the winner can ensure it goes through.

The appeal step is now broken. The Appellate Body still has no members. A losing party can file an appeal that nobody can hear, which leaves the panel report unadopted. This is called **appealing into the void**. [foreigndiplomacy](https://foreigndiplomacy.org/articles/wto-appellate-body-mpia-bridge-2026.html)

Some members use a stand-in arbitration system, the Multi-Party Interim Appeal Arbitration Arrangement (MPIA). It had 61 parties as of March 2026. India has not joined it. [foreigndiplomacy](https://foreigndiplomacy.org/articles/wto-appellate-body-mpia-bridge-2026.html)[archive.nfprc.org](https://archive.nfprc.org/glossary/wto-dispute-settlement-mechanism/)

```mermaid
flowchart TD
    P["Panel report"] --> Q{"Appealed?"}
    Q -->|"No"| R["Adopted by Dispute Settlement Body"]
    Q -->|"Yes, but no body or agreed substitute"| V["Stuck: not adopted"]
    Q -->|"Yes, under agreed arbitration"| S["Arbitrators decide appeal"]
    R --> T{"Losing member complies by deadline?"}
    S -->|"If breach confirmed"| T
    T -->|"Yes"| U["Member changes its own measure"]
    T -->|"No"| W["Negotiated compensation or authorized retaliation"]
```

**Retaliation** means the winner receives permission to withdraw trade benefits from the loser, for example by raising its own tariffs, up to a level matching the harm. Compensation and retaliation are meant to be temporary substitutes for compliance.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: *India – Quantitative Restrictions* (case DS90)

The United States brought the complaint. India had reached settlements with several other complaining members.

**Step 1. Classify the measure.**  
These were quantity limits, so the general ban on quantitative restrictions applies.  
*Why first:* the form of a measure determines which promise is at stake.

**Step 2. Identify the defense.**  
India invoked Article XVIII:B.  
*Why:* a restriction that breaks a general rule can still be lawful if an exception's conditions are met.

**Step 3. Fix the date.**  
The panel judged the facts as of its creation on 18 November 1997.  
*Why:* reserves move, so "was it justified?" needs a "when?". [wto](https://www.wto.org/english/res_e/publications_e/ai17_e/gatt1994_art18_jur.pdf)

**Step 4. Test the level.**

$$
\frac{25.1}{16} \approx 1.57
$$

Reserves were about 57% above the IMF's adequate level.  
*Why:* this tests the "inadequate reserves" condition.

**Step 5. Test the direction.**  
Reserves were US$17 billion in March 1996 and US$22.4 billion in March 1997, then US$25.1 billion in November. [wto](https://www.wto.org/english/res_e/publications_e/ai17_e/gatt1994_art18_jur.pdf)

$$
\frac{25.1-17.0}{17.0}\times 100 \approx 47.6\%
$$

*Why:* a comfortable level could still be in serious trouble if it were collapsing. This one had been rising, and the panel found neither a serious decline nor a threat of one.

**Step 6. Test removal.**  
India argued that lifting the limits at once would endanger its reserves. The IMF's view was that macroeconomic policy instruments alone could manage the external position, meaning tools such as interest rates, the exchange rate and the government budget.  
*Why:* to keep a restriction under the supplementary note, a return of trouble must be clearly likely and follow fairly soon. A distant possibility is not enough. [wto](https://www.wto.org/English/Tratop_E/dispu_e/90abr.pdf)

**Step 7. Reach the finding.**  
The restrictions were not justified. The Appellate Body, then functioning, agreed.

**Step 8. Trace enforcement.**  
The reports were adopted on 22 September 1999. India and the United States then negotiated deadlines: April 2000 for most items and April 2001 for up to 715 others. India later reported that it had removed the last restrictions effective 1 April 2001.  
*Why it matters:* the ruling created an obligation, and India's government carried out the change. Winning did not remove the limits overnight. [italaw18127569%20 %20India%20 %20Quantitative%20Restrictions%20 %20Status%20Report%2C%20July%2014%2C%202000%20%28English%29 +2](https://www.italaw.com/sites/default/files/case-documents/trade/DS90/italaw18127569%20-%20India%20-%20Quantitative%20Restrictions%20-%20Status%20Report%2C%20July%2014%2C%202000%20%28English%29.pdf)

**Where the evidence was arguable.** "Adequate" depends on the yardstick. The panel report also records a stricter measure, based on short-term foreign obligations, under which more than US$27 billion would have been needed. The panel gave great weight to the IMF's assessment while also examining other evidence. A good analysis states which yardstick it uses and why. [jusmundi](https://jusmundi.com/en/document/decision/en-india-quantitative-restrictions-on-imports-of-agricultural-textile-and-industrial-products-report-of-the-panel-tuesday-6th-april-1999)

#### Your turn: the December dip

> [!question] Faded Example  
> After the panel was created, Asia was in a currency crisis, and India's reserves dipped to US$23.9 billion in December 1997.  
> [wto](https://www.wto.org/english/res_e/publications_e/ai17_e/gatt1994_art18_jur.pdf)
>
> - **Step 1 (done):** the change was $23.9-25.1=-1.2$ billion.
> - **Step 2:** calculate the percent change.
> - **Step 3:** compare the new level with US$16 billion, treating that benchmark as roughly still valid.
> - **Step 4:** does the dip by itself revive India's defense? Why?

> [!check]- Answer & Why  
> **Step 2:** $(-1.2/25.1)\times 100 \approx -4.8\%$.
>
> **Step 3:** $23.9/16 \approx 1.49$, so reserves remained about 49% above the benchmark.
>
> **Step 4:** No. A decline is not automatically a *serious* decline. Its seriousness depends on its size and on the cushion that remains. Reserves also reached US$26.2 billion in April 1998 and stood at US$24.1 billion at the end of June. A sustained, steep fall toward the benchmark would have called for a different analysis. [wto](https://www.wto.org/english/res_e/publications_e/ai17_e/gatt1994_art18_jur.pdf)

#### Misconception repair

**"A trade deficit automatically gives a country the right to restrict imports."**  
It does not. India imported more goods than it exported *while its reserves were rising*, and it lost. A deficit means the country must finance the gap or draw down assets. It is not by itself an economic loss: buyers receive goods, and foreigners may willingly lend or invest. A deficit can contribute to reserve trouble, but the trouble has to be shown. Even then, other conditions still apply.

**"The WTO can repeal a country's tariff."**  
It cannot rewrite national law or instruct customs officers. In DS90, the Appellate Body's output was a recommendation that the Dispute Settlement Body ask India to bring its measures into conformity with its obligations. That is a real legal obligation backed by possible retaliation, but the member itself must change the measure. [wto](https://www.wto.org/English/Tratop_E/dispu_e/90abr.pdf)

**The void in practice.** In a later dispute, a panel examined India's duties of 10% and 20% on goods such as mobile phones and base stations, where India's bound rate was 0%. It ruled against India on central claims. India appealed the reports in the Japanese and European Union cases in 2023, to a body that could not hear them. [WT/DS588/R/Add.1 17 April 2023 (23-2702) Page: 1/129 Original: English +2](https://www.wto.org/english/tratop_e/dispu_e/588r_a_e.pdf)

This was a tariff-binding case, not a replay of the balance-of-payments defense. It shows that *finding a breach* and *being able to enforce the finding* are separate questions.

---

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> In four or five sentences, explain how India could have a goods trade deficit and still fail the balance-of-payments test.

> [!check]- Answer & Why  
> A goods trade deficit is only one part of the balance of payments. Other current-account receipts and financial inflows can cover it. In India's case, financial inflows exceeded the current-account deficit, so reserves rose. The legal exception asks whether reserves are seriously declining, threatened or inadequate, or whether removing the limits would soon produce those conditions. The evidence did not show this.
>
> A strong answer connects **financing → reserve position → legal condition**. Saying only "the IMF disagreed with India" leaves out the causal link.

> [!question] Part 2: A new case  
> Country K is a hypothetical developing WTO member outside the stand-in appeal arrangement. It runs a trade deficit.
>
> **Year 0:** reserves have fallen from $30 billion to $14 billion in 12 months, and are still falling. The IMF puts adequacy at $22 billion. K does two things:
>
> - raises its bicycle tariff from 10% to 30% for all members (bound rate: 35%);
> - places quotas on a broad range of consumer imports.
>
> **Year 2:** reserves are $36 billion and rising, adequacy is $24 billion, and the quotas remain. No evidence suggests that removing them would soon cause trouble. A member brings a case, the panel rules against K, and K appeals.
>
> Assess (a) the bicycle tariff, (b) the quotas at Year 0, (c) the quotas at Year 2, and (d) what the ruling can enforce.

> [!check]- Answer & Why  
> **(a)** The tariff is within the bound rate and applied equally. It breaks neither promise, so K needs no balance-of-payments defense for it. It can still raise costs for buyers.
>
> **(b)** The quotas touch the ban on quantity limits, but the defense is strong. Reserves fell $(14-30)/30 \approx -53\%$ and are only $14/22 \approx 64\%$ of the adequate level. K must still show the quotas go no further than necessary, explain why price-based measures would not do, and follow WTO consultation requirements.
>
> **(c)** The original reason has gone. Reserves are $36/24 = 1.5$ times the adequate level and rising. With no sign that trouble would soon return, K should remove the quotas. A measure that was justified when introduced can become unjustified later.
>
> **(d)** With no functioning Appellate Body and no agreed substitute, K's appeal leaves the report unadopted. The complainant cannot obtain WTO-authorized retaliation on the strength of it. It can negotiate, or seek K's agreement to arbitrate the appeal. K's legal obligations still exist, but the route to enforcing this finding is blocked.

---

### Retention Anchors

**Core primitives**

- **Binding:** a tariff ceiling, which may sit above the rate actually charged.
- **MFN:** equal tariff treatment across members, with listed exceptions.
- **Balance-of-payments exception:** a conditional, temporary permission tied to reserves.
- **Ruling:** an obligation on a member, not a direct repeal of its law.

**Causal edges**

- Current-account deficit **+** larger financial inflows → reserves can rise.
- Serious reserve decline, threat or inadequacy → a restriction may be justified.
- Conditions improve → restrictions must be relaxed or removed.
- Adopted finding **+** noncompliance → compensation may be negotiated, or retaliation authorized.
- Appeal with no body to hear it → report stays unadopted.

**Boundary conditions**

- A tariff within its binding can still be economically costly.
- A trade deficit does not prove a balance-of-payments emergency.
- Reserve adequacy depends on the date and the yardstick.
- Developing-country status gives access to the XVIII:B test, not an automatic pass.
- A blocked appeal stops adoption of that report. It does not abolish WTO rules or block every dispute.

**Three-question recall:** *Which promise? What do the reserves show? What can be enforced?*

## Surcharge as Stand-In Devaluation: 1971 and Ecuador 2015

## Surcharge as Stand-In Devaluation: 1971 and Ecuador 2015

### Advance Organizer

**Where this fits.** You know that tariffs often miss the trade deficit. This unit asks what happens when a government uses a tariff on purpose to close an external payments gap.

**Three refreshers**

- **Impossible trinity:** a country cannot have a fixed exchange rate, free capital movement and independent monetary policy all at once.
- **Why tariffs miss:** the current account equals national saving minus investment, so a tariff that leaves that difference unchanged tends not to close the gap.
- **India at the WTO:** trade rules allow some import restrictions to protect the balance of payments, but the claim can be tested.

**The problem to solve.** A country is paying out more foreign money than it earns. It can devalue, tax imports or cut spending. Which of these is available, what does it do, and who bears the cost?

> [!question] Entry Prediction  
> A country uses the US dollar as its money. Its oil earnings collapse. To imitate a devaluation it cannot carry out, it adds an extra tax on many imports. Which important effect of a real devaluation will be **missing**?

> [!check]- Answer & Why  
> The boost to **exporters**. A devaluation makes imports dearer *and* makes each unit of export sales worth more in home money. An import tax does only the first. It can even hurt exporters who buy imported parts.

### Concrete-to-Abstract Model

#### Case 1: United States, 1971

Under the fixed-rate system of the time, foreign central banks could exchange dollars for US gold. US officials believed the dollar was too expensive, especially against the Japanese yen and German mark.

On 15 August 1971, President Nixon ended gold conversion and imposed a 10 percent surcharge on all dutiable imports (goods that already faced a tariff). The aim was to force other countries to revalue their currencies, meaning to raise their value against the dollar. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

An **import surcharge** is an extra tariff stacked on top of existing tariffs, usually across many goods and announced as temporary.

In December, a deal signed at the Smithsonian Institution in Washington reset exchange rates, including a 16.9 percent revaluation of the yen, and the surcharge was removed. How much the surcharge itself caused this is uncertain: closing the gold window alone may have triggered enough speculative activity against the dollar. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

#### Case 2: Ecuador, 2015

Ecuador had adopted the US dollar in 2000. This is **dollarization**: using a foreign currency as the country's own money. There is no national exchange rate to lower, and Ecuador's central bank cannot create dollars.

Banks there can still create dollar *deposits* by lending; they do not simply pass along earlier deposits. But they cannot create the dollar reserves needed to settle payments abroad.

Then two things happened together:

- Oil prices fell sharply.
- The dollar strengthened. Neighbouring Colombia's peso, for example, lost 33.6% of its value against the US dollar in 2015. Ecuador's goods became relatively expensive without Ecuador doing anything. [bk.mufg.jp](https://www.bk.mufg.jp/report/ecolatin2016/Colombia_MP_4Q15.pdf)

IMF (International Monetary Fund) staff reported that in 2015 the current account deficit worsened to US$2.2 billion (from 0.6 billion in 2014). [imf](https://www.imf.org/en/news/articles/2019/03/21/pr1985-ecuador-imf-executive-board-concludes-2016-article-iv-consultation-with-ecuador)

In March 2015 Ecuador imposed surcharges between 5% and 45%. The rates were tiered: 5 per cent on "non-essential capital and primary capital goods" (such as some machinery and materials), up to 45 per cent on final consumer goods, with 15 and 25 per cent tiers between. [wto](https://www.wto.org/english/news_e/news17_e/bop_24jul17_e.htm)[wto](https://www.wto.org/english/news_e/news16_e/bop_17feb16_e.htm)

#### The structure underneath

There are two basic ways to shrink an external gap.

- **Expenditure switching:** change relative prices so that buyers move from foreign goods to home goods (or foreigners buy more of yours).
- **Expenditure reducing:** shrink total spending, so imports fall along with everything else.

```mermaid
flowchart TD
    G["External gap: foreign money paid out exceeds money earned"]
    G --> SW["Switch spending: change relative prices"]
    G --> RD["Reduce spending: cut total demand"]
    SW --> DV["Devaluation"]
    SW --> SC["Import surcharge"]
    DV --> A["Imports dearer: imports fall"]
    DV --> B["Exporting pays more: exports rise"]
    SC --> C["Covered imports dearer: they fall"]
    SC --> D["Government collects revenue"]
    RD --> E["Imports fall"]
    RD --> F["Home sales and jobs fall too"]
    R["Dollarized: no national rate to devalue"] -.blocks.-> DV
    T["Trade commitments: need a legal justification"] -.limits.-> SC
```

**The invariant.** Whatever the tool, the current account still equals saving minus investment. A surcharge can change relative prices, but it narrows the overall gap only if saving also rises relative to investment. That can happen if households spend less in total, or if the government keeps the revenue instead of spending it.

A deficit is not automatically a loss: buyers received goods, and it can finance useful investment. The difficulty arises when the borrowing or asset sales that pay for it cannot be sustained.

### Worked → Faded Practice + Misconception Repair

#### Worked example: three tools, one gap

*Hypothetical country.* Imports are $100, exports are $80, so the gap is $20. Assume world prices stay fixed, there is no earlier tariff, and import volume falls 1% for each 1% rise in its home price. These are first-round estimates, holding other things equal.

**Tool A: a 10% surcharge on all imports**

1. The home price of imports rises 10%, so volume falls 10%.
2. Payments to foreigners fall from $100 to $90. The surcharge money does not go to foreigners.
3. Exports have no direct reason to change: $80.
4. New gap: $90-80=\$10$. Government revenue: $10\% \times 90=\$9$.

**Tool B: a 10% devaluation** (foreign money costs 10% more in home currency; assume the country has its own currency)

1. Imports again fall to $90, because their home price rises.
2. Exporters receive more home currency per sale. Assume they expand volume by 5%.
3. Export earnings become $80\times1.05=\$84$.
4. New gap: $90-84=\$6$. No tariff revenue.

In reality, trade volumes adjust slowly, so the gap may first widen (the J-curve). Debts in foreign currency also become heavier.

**Tool C: spending cuts**

1. Assume each $1 fall in total spending, after all multiplier rounds, cuts imports by $0.25.
2. To cut imports by the full $20, spending must fall by $20/0.25=\$80$.
3. Only $20 of that fall is imports. The other $60 is lost sales of home production, with jobs at risk.

The lesson is not that one tool always wins. Switching relies on buyers and producers responding. Reducing closes the gap through lower spending and, often, higher unemployment.

#### Faded practice

> [!question] Your turn  
> Same country. The government imposes a **20%** surcharge but exempts fuel and medicine, which are $40 of the $100 in imports.
>
> 1. What is the new gap?
> 2. How much revenue is collected?
> 3. What rate on the covered goods would close the whole gap? Solve $60(1-r)+40=80$ and interpret $r$.

> [!check]- Answer & Why
>
> 1. Covered imports fall from 60 to $60\times0.80=48$. Total imports are $48+40=88$, so the gap is **$8**.
> 2. Revenue is $0.20\times48=$ **$9.60**.
> 3. $60(1-r)=40$, so $r=1/3$, about **33%**.
>
> **Why:** exemptions shrink the base, so a high headline rate does less than it appears to. Closing the gap needs a much higher rate on the remaining goods, which strengthens the incentive to smuggle and raises costs for firms that use those goods.

The 1971 case shows the same gap between headline and coverage. The "10%" surcharge applied to only about 52 percent of U.S. imports. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

#### Misconception 1: "A surcharge works exactly like a devaluation"

| Question | Devaluation | Import surcharge |
| --- | --- | --- |
| Which prices change? | Foreign money in general | Covered imports only |
| Direct help to exporters? | Yes | No |
| Tariff revenue? | No | Yes |
| Foreign-currency debt burden | Rises relative to home income | No direct exchange-rate effect |
| Trade-rule exposure | Usually not a tariff breach | Can breach tariff bindings |
| Ease of targeting | Broad | Rates and exemptions can differ |

One participant account of 1971 called the surcharge "an implicit devaluation on the import side". The last three words matter. A uniform import tax **paired with** an equal export subsidy would come much closer to a devaluation, although capital flows and debts could still behave differently. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

With a floating currency there is another problem. Fewer imports mean less demand for foreign money, so the home currency may appreciate. This **exchange-rate offset** cheapens uncovered imports and squeezes exporters. A dollarized Ecuador had no national rate to create that offset, but it gained no export boost either.

#### Misconception 2: "Tariffs are only used to protect particular industries"

A tariff can have several purposes: raising revenue, bargaining, or saving foreign exchange. In 1971 the surcharge was a bargaining lever. Ecuador presented its surcharge as a balance-of-payments safeguard.

Purpose does not erase side effects. Both measures also shielded home producers from some competition.

#### What happened, and what the rules said

**1971.** The rules then came from the General Agreement on Tariffs and Trade (GATT), the forerunner of the WTO. A GATT review group considered that the surcharge, as a trade restrictive measure, was inappropriate, despite US disagreement and an IMF view that it could be justified temporarily. [nber](https://www.nber.org/system/files/working_papers/w17749/w17749.pdf)

**Ecuador.** WTO members were divided on whether the application of the import surcharge complied with WTO rules. After an earthquake in April 2016, the phase-out was delayed, and removal came in June 2017. [wto](https://www.wto.org/english/news_e/news17_e/bop_24jul17_e.htm)

The surcharge did not act alone. The UN's regional economic commission reported that public investment bore the brunt of the cuts in government spending in 2015. It also linked a mid-year upsurge in inflation to the surcharges. [repositorio.cepal.org](https://repositorio.cepal.org/server/api/core/bitstreams/b2f2cbb6-56fd-43ee-8b28-20eede28afaa/content)

So Ecuador was **switching and reducing at once**. A fall in imports cannot all be credited to the surcharge.

**Link to Argentina 2001–02.** Argentina's currency board blocked ordinary devaluation, leaving painful internal devaluation, then crisis and the end of the peg. Ecuador had gone further by giving up a national currency altogether. A surcharge offers a partial switching tool, but it does not supply dollars or restore exporters' competitiveness by itself.

**A recent echo.** Congress wrote a limited surcharge power for balance-of-payments problems into Section 122 of the Trade Act of 1974. A 10% *ad valorem* surcharge (a percentage of import value) under it ran from February to July 2026. In May, the US Court of International Trade ruled 2–1 that the proclamation had not identified the kind of payments deficit the law requires. The government appealed. The lesson: a trade deficit and a "balance-of-payments deficit" in a legal text need not mean the same thing. [pwc](https://www.pwc.com/ca/en/services/tax/publications/tax-insights/us-court-strike-down-section-122-tariffs-2026.html)

### Exit Check (Production & Transfer)

> [!question] A new case  
> Sarova pegs its currency through a currency board. Many firms owe debts in dollars. Its WTO tariff ceilings are close to the tariffs it already charges. Imports are $60 billion and exports $45 billion.
>
> A minister proposes a 15% surcharge, exempting one third of imports, and says it is "the same as a 15% devaluation."
>
> Assume no earlier tariff, fixed world prices, and a 1% fall in covered import volume for each 1% rise in price.
>
> 1. Calculate the new gap.
> 2. Explain two ways the claim is wrong.
> 3. What must Sarova consider under trade rules?
> 4. If the gap must close fully, what else could happen, and at what cost?
> 5. What would change if Sarova's currency floated?

> [!check]- Answer & Why
>
> 1. Covered imports are $40bn and fall to $40\times0.85=34$. Adding $20bn of exempt imports gives $54bn. The gap falls from **$15bn to $9bn**, other things equal.
> 2. The surcharge gives exporters no direct boost and leaves a third of imports untouched. Unlike devaluation, it raises tariff revenue and does not directly make dollar debts heavier by changing the exchange rate.
> 3. The surcharge would probably exceed Sarova's tariff ceilings. Sarova would need a valid balance-of-payments exception, consultation at the WTO, and a credible plan to remove the measure. Other members may dispute it.
> 4. Spending cuts could reduce imports further, but would also reduce home sales and employment. A higher surcharge would raise living and input costs and legal risk. Devaluing would require changing the currency-board rule and would worsen the burden of dollar debts. Financing the gap for a while can spread adjustment over time, if funds are available.
> 5. A floating currency could depreciate and do some switching without a tariff, though dollar debts would still become heavier. If Sarova added a surcharge, currency appreciation relative to where it would otherwise be could offset part of the effect.
>
> **Why:** a good answer checks the exchange-rate system, the legal limit, the size of the covered base and the total spending response before judging a tool.

### Retention Anchors

**Core primitives**

- **Import surcharge:** an extra, usually broad and temporary, tariff.
- **Expenditure switching:** changes *what* people buy.
- **Expenditure reducing:** changes *how much* people spend.
- **Dollarization:** foreign money replaces national money, so there is no national exchange rate to devalue.

**Causal edges**

- Devaluation → dearer imports **and** more rewarding exports.
- Surcharge → dearer covered imports + revenue, with no direct export boost.
- Spending cuts → fewer imports **and** fewer home sales.
- Surcharge under a float → possible appreciation → partial offset.

**Boundary conditions**

- Exemptions and weak buyer response reduce the effect.
- Imported inputs can turn an import tax into a burden on exporters.
- The overall gap depends on saving relative to investment.
- A balance-of-payments purpose does not automatically make a surcharge lawful.

**One question to carry forward:** *Which prices change, what happens to total spending, and which options do the currency system and trade commitments leave open?*

## Chapter 7 Synthesis: Tariffs, Trade Transmission, and Trade Rules

**[Inference] This label covers the whole sheet.** I built it from your unit anchors, which I have not re-verified line by line, and I invented all the practice countries and numbers. Your source list also cuts off at its last entry.

### Cross-Unit Mental Model Map

**Check these first.** If any is shaky, revisit it before going on.

- **Price level vs. inflation:** how high prices are, versus how fast they keep rising.
- **Saving and investment ($S$, $I$):** national saving is what households, firms and government don't use up on current consumption. Investment is spending on new equipment, buildings and inventories.
- **Appreciation:** your currency buys more foreign currency than before.
- **Reserves:** foreign money and similar assets held by the central bank.
- **Multiplier:** one person's lost income cuts their spending, which cuts someone else's income.

**One concrete story:** a country taxes imported steel. Steelmakers may gain, carmakers pay more, and a partner may hit back at soybeans. The map shows these links in general form.

```mermaid
flowchart TD
    CA["Comparative advantage: gains from trade, with winners and losers"] --> T["Tariff raises the cost of trading"]
    R["WTO promises: binding, MFN, conditional exceptions"] -->|"test legality of"| T
    T --> PT["Pass-through: who bears the tax at each stage"]
    PT --> D["Dearer covered imports"]
    D --> H["Home rivals can expand or raise prices"]
    D --> IN["Taxed inputs raise costs: less output, fewer jobs"]
    D --> TD["Trade diversion to other suppliers"]
    D --> PL["Higher price level: temporary extra inflation"]
    D --> FX["Under a float, currency may appreciate"]
    FX -->|"partly offsets"| D
    FX --> X["Exporters lose sales or income"]
    IN --> X
    T --> RT["Partner retaliates"]
    RT --> X
    X --> M["Lower incomes, then multiplier effects"]
    TD --> BB["Bilateral balance changes"]
    T -->|"only if it shifts"| SI["Saving minus investment"]
    SI --> OB["Overall balance changes"]
    R --> E["Ruling, then compliance, compensation or retaliation"]
```

### Side-by-Side Discrimination Table

| Don't confuse | Use the first when asking... | Use the second when asking... | Failure mode |
| --- | --- | --- | --- |
| **Who pays** vs. **who bears** | Who sends Customs the money? | Whose price or income changed? | "The importer pays, so foreigners bear none" (or all) |
| **Input** vs. **finished-good tariff** | Do home firms *use* the good? | Do home firms *compete* with it? | Counting protected jobs but not squeezed users |
| **Higher price level** vs. **ongoing inflation** | Did prices step up once? | Do they keep rising faster? | Treating one step as an endless climb |
| **Bilateral** vs. **overall balance** | What happened with one partner? | What happened with all partners? | Calling diversion a smaller total deficit |
| **Trade diversion** vs. **more home output** | Did the supplier change? | Did home production rise? | Assuming lost imports become home jobs |
| **Currency offset** vs. **retaliation** | Did a market price (the exchange rate) move? | Did a partner government respond? | Blaming all export losses on one of them |
| **Devaluation** vs. **surcharge** | Do import *and* export incentives change? | Are only covered imports taxed? | Expecting a surcharge to boost exports directly |
| **Spending switching** vs. **reducing** | Did *what* people buy change? | Did *how much* they spend change? | Assuming a switch automatically cuts total spending |
| **Applied rate** vs. **binding** | What is charged today? | What ceiling was promised? | Calling every tariff increase a breach |
| **Trade deficit** vs. **reserve problem** | Do imports exceed exports? | Are reserves seriously falling, threatened or inadequate? | Using a deficit alone as a legal defense |

A real-world boundary: as of August 2026, India's appeal of a panel report on its tariffs on information and communications technology goods remained pending because the Appellate Body was not functioning. I cannot verify its status today. [etvbharat](https://www.etvbharat.com/en/bharat/currently-nine-trade-disputes-pending-against-india-under-wto-rules-says-govt-enn26080403616)

### Interleaved Practice Set

Write your answer and your causal chain before opening each one.

> [!question] Problem 1: The washer switch  
> Aland buys washers from Borduria at $500. Cordia offers them at $550, and Aland's own firms at $590. Aland puts a 20% tariff on Borduria only. Pre-tariff prices and the number of washers bought stay the same, and Cordia can supply them all.  
> What happens to the buyer's price, tariff revenue, the balance with Borduria and total import spending?

> [!check]- Answer & Why
>
> - Borduria's washer now costs $500 × 1.20 = **$600**, so buyers switch to Cordia at **$550**.
> - Buyers pay $50 more per washer.
> - Washer tariff revenue is **zero**, because nobody buys the taxed washer.
> - Imports from Borduria stop, so that bilateral washer deficit disappears.
> - Total washer import spending **rises 10%**, from $500 to $550 per washer.
> - Home firms, at $590, gain no sales.
>
> **Why:** this is trade diversion. A smaller bilateral gap says nothing by itself about the total gap or home jobs.

> [!question] Problem 2: The can maker  
> A can costs $100 to make, including $40 of aluminum. A 25% tariff raises the price of *all* aluminum the firm buys by 25%, because home suppliers match the import price. The can sold for $120, and the firm can raise that by only 4%.  
> A minister says, "This helps manufacturing." A critic says, "Inflation will now rise forever." Assess both.

> [!check]- Answer & Why
>
> - Aluminum goes from $40 to $50, so cost goes from $100 to **$110**.
> - The can's price goes from $120 to **$124.80**.
> - The margin falls from $20 to **$14.80**.
>
> **Minister:** aluminum producers can gain while can makers are squeezed. "Manufacturing" is not one group.
>
> **Critic:** a one-time tariff suggests a higher price level and temporary extra inflation. Lasting acceleration would need something more, such as second-round wage and price effects or further tariff increases.

> [!question] Problem 3: Two budgets, one tariff  
> A country has $S = 180$ and $I = 220$, with no net income or gifts from abroad. A broad tariff raises $10 in revenue and lowers private saving by $4. Investment is unchanged.  
> Find the new trade balance if government (a) saves all $10, or (b) spends all $10, with its other finances unchanged.

> [!check]- Answer & Why  
> The starting balance is $S - I = 180 - 220 = -40$.
>
> - **(a)** $S = 180 - 4 + 10 = 186$, so the balance is **−34**. The deficit shrinks.
> - **(b)** $S = 180 - 4 = 176$, so the balance is **−44**. The deficit grows.
>
> **Why:** the same tariff can go with different deficits. Ask what happens to saving and investment. A currency move is part of how trade adjusts to match them.

> [!question] Problem 4: No currency to devalue  
> Calda uses another country's money. Its reserves are falling fast, and it adds a temporary 15% surcharge on consumer imports, taking some rates above their bindings.  
> Why choose this over devaluation? Name two ways it could disappoint. Does falling reserves settle legality?

> [!check]- Answer & Why
>
> - **Why a surcharge:** Calda has no national exchange rate to devalue. A surcharge makes covered imports dearer and raises revenue.
> - **How it could disappoint** (any two): broad exemptions, weak buyer response, no direct export boost, costs on exporters if covered goods are also inputs, retaliation, or total spending staying too high.
> - **Legality:** no. Falling reserves support the case, but the measure must still meet the relevant balance-of-payments conditions and procedures, including being relaxed as conditions improve.

### Novel Transfer Challenge

> [!question] The island cannery  
> Marisol exports canned tuna and has a floating currency. It has a current-account deficit, but its reserves are ample and rising. Its bound tariff on steel sheet is 20%, and it now charges 5%. It proposes 30%, promising jobs, a smaller deficit and legal cover under the balance-of-payments exception.
>
> A can of tuna costs 100 pesos to make, including 42 pesos of steel (tariff included). It sells at a world price of 108 that Marisol cannot influence. Assume all steel, home or imported, rises in price with the full tariff. A large tuna buyer also warns of retaliation.
>
> Advise the government on **legality, the cannery, jobs, the deficit and enforcement**.

> [!check]- Answer & Why  
> **Legality.** The proposed 30% is 10 points above the 20% binding. Ample, rising reserves make a balance-of-payments defense look weak. The current-account deficit alone does not rescue it.
>
> **Cannery.** The pre-tariff steel cost is 42 / 1.05 = 40. At 30% it becomes 40 × 1.30 = 52. Total cost rises from 100 to **110**. At a price of 108, a profit of 8 becomes a **loss of 2** per can. (The steel price rises about 24%, not 25%, because 5% was already charged.)
>
> **Jobs.** Steel producers may hire. The cannery may cut output and jobs. Retaliation would weaken tuna demand further, and lost incomes could spread through the multiplier. Appreciation could add pressure by lowering what tuna sales earn in pesos. The net job effect cannot be found from these facts.
>
> **Deficit.** The total balance changes only to the extent that saving minus investment changes. Lower cannery profits and higher tariff revenue pull on saving, and investment may change too, so the direction is not settled here.
>
> **Enforcement.** A member could bring a complaint. An adopted finding plus noncompliance can lead to negotiated compensation or authorized retaliation. An appeal with no body to hear it can leave the report unadopted, unless the parties use another route such as agreed arbitration. A buyer's *threat* is not the same as WTO-authorized retaliation.
>
> **Advice:** do not adopt the 30% tariff on this case. If steel jobs are the goal, compare more targeted support, counting its budget cost and its own trade-rule limits.

**Final checkpoint:** without looking back, explain one tariff in this order: *which price changes → who gains and loses → what happens to total spending, saving and investment → which promise applies*. If a step stalls, revisit that unit before moving on.


# Sovereign Debt, IMF Rescues, and Transfer

## Greece and Japan: Big Debts, Different Fates

## Greece and Japan: Big Debts, Different Fates

### Advance Organizer

This unit opens the chapter on government debt. It builds on three ideas you already have:

- **IOUs over time:** a borrower can repay a debt, **roll it over** (borrow again to repay the old loan) or **default** (fail to pay as promised).
- **Foreign asset position:** a country can, as a whole, owe the rest of the world or be owed by it.
- **Impossible trinity:** a country cannot have a fixed exchange rate, free movement of money across borders and its own interest-rate policy all at once.

**The problem it solves:** a headline says a government has "huge debt". That alone does not tell you whether a crisis is near. You also need to know **what currency is owed, who can create it, and who holds the IOUs**.

Three terms come first:

| Term | Plain meaning |
| --- | --- |
| **Sovereign** | A national government acting as a borrower |
| **Government bond** | A tradable IOU from a government, with a set repayment date |
| **Yield** | The yearly interest rate a buyer earns at the bond's current market price |

> [!question] Entry Prediction  
> Around 2010, Government G owed about one and a quarter years' worth of its country's total yearly output. Government J owed about two years' worth. One of them soon could not pay private lenders in full. Which one, and what single fact would you want to know before betting?

> [!check]- Answer & Why  
> **G, which was Greece.** J was Japan, with the larger debt. The most useful fact is whether the government owes a currency that its own central bank can create. Debt size matters, but it does not settle the question by itself.

### Intuition to Formalism (Concreteness Fading)

#### Two episodes

**Greece.** Greece used the euro, a currency shared with other countries and issued under the European Central Bank (ECB). In late 2009 a new government revealed that budget deficits were far higher than previously thought. Lenders demanded much more interest, and by 2012 the market yield on Greek government bonds was closer to 30%. Other euro governments and international institutions provided emergency loans. Even so, March 2012 ended with a default on approximately €200 billion of bonds. [Wikipedia +2](https://www.wikipedia.org/wiki/Merkozy)

**Japan.** Japan owed far more relative to its output, yet in 2012 its government could borrow for ten years at about 1% a year. Its debt was in yen, its own currency. Most of it was held inside Japan, and Japan as a whole was a net lender to the rest of the world.

#### Worked example: a Japanese bond comes due

A ¥10 billion bond held by a pension fund must be repaid. A commercial bank also holds ¥10 billion of older government bonds that are not yet due. The government has no spare cash.

Japanese law generally bars the Bank of Japan from buying new bonds straight from the government. It can buy **existing** bonds from banks.

| Step | What happens, and why | Bank of Japan | Commercial bank | Government |
| --- | --- | --- | --- | --- |
| **A** | The Bank of Japan buys the old bonds, so the bank has funds it wants to place | Bonds **+10**; bank reserves owed **+10** | Bonds **−10**; reserves **+10** | No change |
| **B** | The government sells a new bond to the bank, to raise the repayment money | Bank reserves **−10**; government account **+10** | Reserves **−10**; new bond **+10** | Cash **+10**; bonds owed **+10** |
| **C** | The government repays the pension fund through its bank | Government account **−10**; bank reserves **+10** | Reserves **+10**; fund's deposit **+10** | Cash **−10**; bonds owed **−10** |

Add up the three rows:

- **Government:** it owes the same total as before. A new IOU replaced an old one.
- **Bank of Japan:** it holds 10 more in bonds and owes banks 10 more in reserves.
- **Commercial bank:** reserves and deposits are both 10 higher. Its bond total is unchanged.
- **Pension fund:** it swapped a bond for a deposit, so **broad money** rose by 10.

No saver's deposit was lent out to start this chain. The central bank **created reserves** by typing them into the bank's account in step A.

#### Faded example: the same bill inside a currency union

> [!question] Complete the chain  
> A euro-area government owes €10 billion today and has €2 billion in cash. Private lenders refuse to buy its new bonds.
>
> 1. The shortfall is €___ billion.
> 2. Can the government order its national central bank to create euros and buy bonds? ___
> 3. Name three ways the gap could still be closed or left unpaid.

> [!check]- Answer & Why
>
> 1. **€8 billion**, because $10 - 2 = 8$.
> 2. **No.** Euro creation is governed by rules for the whole union, decided through the ECB. EU rules also forbid the central bank from lending directly to governments.
> 3. **Raise taxes or cut spending** (often too slow for a bill due today), **obtain official loans** from outside lenders, or **default** on some of what is owed. A shared central bank may support the bond market, but one member cannot command it to.

#### From episode to rule

```mermaid
flowchart TD
    A["Government bond comes due"] --> B{"Will private lenders buy new bonds at a bearable rate?"}
    B -->|Yes| C["Roll over"]
    B -->|No| D{"Is the debt in a currency its central bank can create, and will that bank support it?"}
    D -->|Yes| E["Central bank buys bonds, rollover continues"]
    E --> F["Possible costs: inflation, weaker currency"]
    D -->|No| G["Raise taxes, cut spending, or find official loans"]
    G -->|Not enough| H["Default"]
```

**The invariant rule:** a payment crisis arrives when a government cannot obtain the **currency it owes** by the **date it owes it**. What matters is the full set of ways to obtain it, not the debt total alone.

### First-Principles Mechanism & Misconceptions

#### Three sovereign powers

1. **Tax.** A government can legally require payments from people and firms across the economy. A household cannot require anyone to pay it. The limit is what the economy produces and what people will accept.
2. **Roll over.** A government has no expected lifetime or retirement date. It can replace maturing bonds with new ones for generations, as long as buyers keep coming.
3. **Issue money.** Through its central bank, a government with its own currency has a possible source of that currency. A household, or a government owing someone else's currency, does not.

<!-- tapestry-visual:start id=ch08.it01.v1 -->
![Three side-by-side panels. A household can only earn more or cut spending. A government owing its own currency can tax, roll over, or issue money, limited by inflation and currency weakness. A government owing a currency it cannot issue can tax or roll over, but its issue-money door is shut.](Attachments/ch08_it01_v1.jpg)
*Same bill, different exits: only the middle borrower has its own money-issuing route, and that route has limits.*
<!-- tapestry-visual:end id=ch08.it01.v1 -->

In the panels, compare the **Issue money** door. It is missing for the **Household**, open with a limit for the **Own-currency government**, and shut for the **Borrowed-currency government**.

#### Central-bank backstop

A **central-bank backstop** is a central bank's believable readiness to buy government bonds (or lend against them) when private buyers pull back. It works like a **lender of last resort** for the government bond market.

- **Why it helps:** lenders know a buyer exists, so they are less worried that the money will be missing on the due date.
- **Why readiness can be enough:** in July 2012 the ECB's president promised to do "whatever it takes" to preserve the euro, and a bond-buying programme with strict terms followed. Yields in several stressed members fell, although that programme has never been used.
- **Boundary:** this came after Greece's default, and support depended on terms and on a union-wide decision.

Today the Bank of Japan is a very large holder of its government's debt, with 46.7% of JGBs (Japanese government bonds) in June 2026. [yxinsights](https://www.yxinsights.com/p/what-are-jgbs)

#### Currency-union constraint

The **currency-union constraint** means that a member government owes a currency it does not control. A single member has:

- no power of its own to create that currency for its bills;
- no separate policy interest rate to lower in its own recession;
- no separate exchange rate to let fall, which would make its exports cheaper.

This is the impossible trinity at work: members get a locked exchange rate and free money movement, and give up independent monetary policy. Greece therefore had to regain competitiveness through **internal devaluation**, meaning lower wages and costs. In 2015, when emergency central-bank support for Greek banks was capped, banks closed and limits were placed on withdrawals and transfers abroad.

#### Misconception 1: "Government debt is just household debt"

> [!question] Predict  
> "A government must pay its debt down to zero, or it will go bankrupt. The safe response is always to cut spending, as a family would." Is this right?

> [!check]- Answer & Why  
> **Refute:** a government has to meet each payment as it comes due. It does not need to reach zero debt by any final date, because it can roll over.
>
> **Repair:** the family comparison also fails on spending. One family cutting back barely changes its own salary. A government cutting back reduces other people's incomes (**spending–income identity**), the **multiplier** can enlarge the fall, and tax receipts then drop. Greece's output fell by about a quarter between 2008 and 2013, during a period of deep cuts and tax rises.
>
> **What survives of the analogy:** interest has to be paid, lenders can refuse, and borrowing in a currency you cannot create is dangerous.

#### Misconception 2: "Its own currency means unlimited borrowing"

> [!question] Predict  
> "Japan can create yen, so its government can borrow any amount with no consequences." What could go wrong?

> [!check]- Answer & Why  
> **Refute:** creating yen can secure a payment in yen. It cannot create more doctors, oil or factory capacity.
>
> **Repair:** there are at least four limits.
>
> - **Inflation:** money-financed spending beyond **potential output** raises prices. In extreme cases it has led to **hyperinflation**.
> - **Exchange rate:** a weaker currency makes imports dearer (**pass-through**).
> - **Interest cost:** fighting inflation means higher rates, which reach the government as old bonds are replaced.
> - **Choice:** an own-currency government can still default. In 1998 Russia, struggling to defend a limited exchange-rate range, stopped paying some ruble debt on schedule.

These limits are visible now. The Bank of Japan lifted its policy rate to around 1.5% on 18 December 2026. The ten-year government yield had already reached 3.07% in September, far above the 1% or so of 2012. Japan's low borrowing cost was never a permanent law. [mlq](https://mlq.ai/news/bank-of-japan-raises-rates-to-15-in-7-2-vote-and-signals-more-hikes/)[assetwhisper](https://assetwhisper.com/japanese-government-bonds-jgb-yields/)

#### A note on Greece's trade deficit

Before 2010 Greece imported much more than it exported. Those imports were not a "loss": Greeks received real goods and services. The vulnerability lay in **how the gap was financed**, through heavy borrowing from abroad in a currency Greece could not issue.

### Contrasting Cases

| Case | Currency owed | Own money route? | Exchange-rate setup | What happened |
| --- | --- | --- | --- | --- |
| **Japan, 2012** | Yen | Yes | Floating | Very large debt, cheap borrowing |
| **Greece, 2010–12** | Euro | No, shared | Currency union | Yields soared, then default |
| **Argentina, 2001–02** | Largely US dollars | No, for dollars | **Currency board**: one peso per dollar | **Deposit freeze**, default, peg broke |
| **Russia, 1998** | Ruble and foreign currency | Yes, for rubles | Managed range | Devaluation and default despite own money |
| **Non-example: a household** | Its country's money | No | Not applicable | Cannot tax or create money, and has a finite earning life |

What the pairs teach:

- **Japan and Greece:** the larger debt was not the one that broke.
- **Greece and Argentina:** one shared a currency and one pegged to another, yet both owed money they could not freely create.
- **Japan and Russia:** an own currency opens an option. It does not force a government to use it, or make using it costless.

Japan also differed in **who held the debt** and in its **external position**: mostly domestic holders and a country that was a net creditor. These supported stability alongside the central bank. Japan's government also owns sizeable financial assets, so its debt after subtracting them is much smaller than the headline total.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain using balance sheets how a central bank buying **old** bonds can help a government sell **new** ones.

> [!check]- Answer & Why  
> The central bank gains the bonds and adds reserves to the selling bank. The bank now holds reserves where it had bonds, and can buy the new issue. The reserves move to the government's account, and the government uses them to repay the maturing bond. The government's total debt is unchanged, while the central bank holds more bonds. The key step is that the central bank creates the reserves; it does not collect them from savers first.

> [!question] 2. Discrimination  
> Which governments lack their own money-issuing route for the debt described?  
> (a) Own currency, debt in own currency  
> (b) Own currency, debt in US dollars  
> (c) Euro member, debt in euros  
> (d) Country that uses the US dollar, debt in dollars

> [!check]- Answer & Why  
> **(b), (c) and (d).** In (b), having a national currency does not help create dollars. Printing local money to buy dollars would tend to weaken the currency. (c) depends on a shared central bank. (d) has given up its own currency (**dollarization**). Case (a) has the route, but still faces inflation and exchange-rate limits.

> [!question] 3. Novel transfer  
> A government with a floating currency owes 1,000 in that currency at an average rate of 1%. One tenth comes due each year. After an import-price shock, the central bank raises rates, and new bonds now cost 3%. It also stops buying bonds. What happens to the first year's interest bill and, other things equal, to the currency? Is this Greece's situation?

> [!check]- Answer & Why
>
> - **Interest bill:** it was $1000 \times 0.01 = 10$. With 100 replaced at 3%, it becomes $900 \times 0.01 + 100 \times 0.03 = 9 + 3 = 12$, assuming the new rate applies for the full year. It keeps rising as more bonds are replaced.
> - **Currency:** higher rates tend to strengthen it, which eases import prices. Other news can push the other way.
> - **Not Greece's constraint:** the central bank can still create this currency and could resume buying in an emergency. Doing so might conflict with its effort to control inflation.

> [!question] 4. Spiral link: multiplier and the two deficits  
> A government cuts purchases by 4. The multiplier is 1.5, and tax receipts change by 0.3 for each 1 change in output. By how much does the deficit improve? Then say why Australia's long external deficit need not end as Greece's did.

> [!check]- Answer & Why  
> Output falls by $4 \times 1.5 = 6$. Tax receipts fall by $6 \times 0.3 = 1.8$. The deficit improves by $4 - 1.8 = 2.2$, not by 4.
>
> Australia has its own floating currency, which can adjust, and its own central bank. Greece had neither. The currency each country's borrowers owed, and any protection against exchange-rate changes, also matter. A long deficit alone does not decide the outcome.

### Retention Anchors

**Primitives**

- **Three sovereign powers:** tax, roll over, and (with its own currency) issue money.
- **Backstop:** a believable central-bank buyer or lender for government bonds.
- **Currency-union constraint:** a member owes money that it cannot create on its own decision.

**Causal edges**

- Central bank buys bonds → reserves are created → rollover becomes easier.
- Lenders refuse + currency cannot be created → taxes, cuts, official loans or default.
- Heavy money creation with no spare capacity → inflation and a weaker currency.
- Higher rates → higher government interest bill as bonds are replaced.

**Refuted misconceptions**

- ✗ "A government is a big household." It can tax and roll over, and its cuts change national income.
- ✗ "Own currency means no limit." Inflation, the exchange rate, interest cost and political choice still bind.
- ✗ "Debt size alone predicts crisis." Check the currency owed, the holders, the backstop and the external position.
- ✗ "A trade deficit is money lost." The question is what was bought and how it was financed.

## Debt Dynamics: Interest, Growth, and the Primary Balance

## Debt Dynamics: Interest, Growth, and the Primary Balance

### Advance Organizer

**Goal.** Given this year's debt, GDP, interest rate, growth rate and budget, you will calculate next year's debt burden and say whether it is rising, falling or holding steady.

**Refreshers**

- **Money values and compounding (ch00.it02):** A nominal value is counted in today's money, a real value is adjusted for price changes, and growth rates multiply.
- **Stocks and flows (ch00.it05):** A stock is a level at a moment, like water in a tub, while a flow is what runs in or out over a period.
- **Greece and Japan (ch08.it01):** Both carried large public debts but had very different fates, so debt size alone does not settle what happens.

**Use this procedure when** someone asks "Is this government's debt getting heavier?", for example after an interest-rate rise, an inflation shock, a currency fall or a budget change.

> [!question] Entry Prediction  
> A country owes 100 and its GDP (the value of what it produces in a year) is 100. This year the government spends 3 more than it takes in, and borrows to cover it. Over the same year, GDP measured in money grows to 106.
>
> Is the debt burden heavier or lighter at year-end? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **Lighter.** Debt rose from 100 to 103, but GDP rose from 100 to 106. The burden went from $100/100 = 100\%$ to $103/106 \approx 97.2\%$.
>
> The naive step is to watch only the debt. The burden compares debt with the economy that has to support it, and here the economy grew faster than the debt.

### Conceptual Why + Worked Example

#### A real episode first

In 1946, after the Second World War, US federal debt held by the public was about $242 billion, roughly **106\% of GDP**. In 1974 it was about $344 billion, roughly **23% of GDP**.

The money owed went *up*, while the burden fell by more than three quarters. GDP in money terms grew more than sixfold, through both real growth and inflation. Low interest rates in the early part of the period and budget surpluses in some years also helped.

#### Three tools

**1. Debt-to-GDP ratio**, written $d$:

$$
d = \frac{D}{Y}
$$

Here $D$ is the debt (a stock) and $Y$ is one year's GDP in money terms (a flow). A ratio of 80% means the debt equals 80% of a year's output.

**2. Primary balance**, written $PB$: government revenue (mostly taxes) minus government spending, **not counting interest**.

- Positive means a **primary surplus**.
- Negative means a **primary deficit**.

The overall budget balance is $PB$ minus interest. Separating them shows what current taxes and programmes are doing, apart from the cost of past borrowing.

**3. Interest–growth differential**, $r - g$:

- $r$ is the average interest rate the government pays on its debt.
- $g$ is the growth rate of GDP.

Both must be nominal, or both real. Interest makes the top of the ratio grow, and GDP growth makes the bottom grow. The differential tells you which is winning.

#### The causal picture

```mermaid
flowchart LR
    D["Debt now"] --> DN["Debt next year"]
    I["Interest: r x debt"] -->|"adds"| DN
    P["Primary balance"] -->|"surplus subtracts, deficit adds"| DN
    Y["GDP now"] -->|"grows at rate g"| YN["GDP next year"]
    DN -->|"top of fraction"| R["Debt ratio next year"]
    YN -->|"bottom of fraction"| R
```

#### Deriving the rule

**Step 1. Accumulate the debt.** Next year's debt is the old debt, plus interest, minus any primary surplus. A primary deficit is a negative $PB$, so subtracting it adds to debt.

$$
D_{next} = D(1+r) - PB
$$

**Step 2. Grow the economy.**

$$
Y_{next} = Y(1+g)
$$

**Step 3. Divide the first by the second**, because the burden is debt *relative to GDP*.

$$
\frac{D_{next}}{Y_{next}} = \frac{D}{Y}\cdot\frac{1+r}{1+g} - \frac{PB}{Y_{next}}
$$

**Step 4. Rename.** Let $pb$ be the primary balance as a share of that same year's GDP.

$$
\boxed{d_{next} = d\,\frac{1+r}{1+g} - pb}
$$

**Step 5. Find the dividing line.** Set $d_{next} = d$ and solve for $pb$. This gives the primary balance that holds the ratio still:

$$
pb^* = d\,\frac{r-g}{1+g}
$$

If the actual $pb$ is above $pb^*$, the ratio falls. If it is below $pb^*$, the ratio rises.

#### Worked example A: a primary deficit, yet the ratio falls

Debt is 800, GDP is 1000, $r = 4\%$, nominal $g = 7\%$, and the primary deficit is 1% of next year's GDP.

| Step | Calculation | Why |
| --- | --- | --- |
| Starting ratio | $800/1000 = 80\%$ | Sets the comparison point |
| Next GDP | $1000 \times 1.07 = 1070$ | The bottom grows |
| Interest | $0.04 \times 800 = 32$ | Cost of past borrowing |
| Primary balance | $-0.01 \times 1070 = -10.7$ | Negative means deficit |
| Next debt | $800 + 32 - (-10.7) = 842.7$ | Both items add to debt |
| Next ratio | $842.7/1070 \approx 78.8\%$ | Divide new by new |

**Verdict:** falling. Debt rose by 42.7, but GDP rose proportionally more.

The dividing line is $pb^* = 0.80 \times (-0.03/1.07) \approx -2.2\%$. This country could run a primary deficit of about 2.2% of GDP and still hold the ratio at 80%.

#### Worked example B: a primary surplus, yet the ratio rises

Now swap the rates, so $r = 7\%$ and $g = 4\%$. The government also tightens to a **surplus** of 1% of GDP.

- Next GDP is $1040$.
- Interest is $56$, and the surplus is $10.4$.
- Next debt is $800 + 56 - 10.4 = 845.6$.
- Next ratio is $845.6/1040 \approx 81.3\%$.

**Verdict:** rising. Holding steady needs $pb^* = 0.80 \times (0.03/1.04) \approx 2.3\%$, and a 1% surplus is not enough.

#### Who pays when inflation surprises? (link to ch03.it05)

Take $d = 80\%$, a fixed $r = 4\%$, 3% real growth and $pb = 0$.

| Inflation | Nominal $g$ | Next ratio |
| --- | --- | --- |
| 2%, as expected | about 5.1% | about 79.2% |
| 8%, a surprise | about 11.2% | about 74.8% |

The surprise raises money GDP, but the interest owed on the old fixed-rate debt does not change. The government's burden shrinks because lenders are repaid in money that buys less.

This does not work for free forever. Once lenders expect higher inflation, new borrowing carries higher interest rates. Debt whose payments rise with prices (inflation-indexed debt) is not eroded this way. Paying for deficits by creating ever more money risks the hyperinflation you studied earlier.

### Faded Example

Debt is 600, GDP is 500, $r = 3\%$, nominal $g = 5\%$, and the primary deficit is 2% of next year's GDP.

**Step 1 (done for you):** $d = 600/500 = 120\%$.

> [!question] Fill in Steps 2 to 5  
> 2. $Y_{next} = \underline{\qquad}$  
> 3. Interest $= \underline{\qquad}$ and $PB = \underline{\qquad}$  
> 4. $D_{next} = \underline{\qquad}$ and $d_{next} = \underline{\qquad}$  
> 5. $pb^* = \underline{\qquad}$, so the ratio is $\underline{\qquad}$.
>
> **Then:** repeat with growth of only 1%. What changes, and why?

> [!check]- Answer & Why  
> 2. $500 \times 1.05 = 525$.  
> 3. Interest is $0.03 \times 600 = 18$. $PB = -0.02 \times 525 = -10.5$.  
> 4. $D_{next} = 600 + 18 + 10.5 = 628.5$, and $d_{next} = 628.5/525 \approx 119.7\%$.  
> 5. $pb^* = 1.20 \times (-0.02/1.05) \approx -2.3\%$. The actual $-2\%$ is above that line, so the ratio is **falling**, though slowly.
>
> **With $g = 1\%$:** GDP is 505 and $PB = -10.1$, so debt is 628.1 and the ratio is about **124.4%**. The new dividing line is $pb^* \approx +2.4\%$. The budget policy is the same share of GDP, but $r - g$ changed sign, so a deficit that was compatible with a falling ratio now goes with a rising one.

### Boundary Conditions & Failure Modes

The accumulation logic is bookkeeping, but the short formula rests on assumptions. Check each one.

**Mixing real and nominal.** Subtracting *real* growth from a *nominal* interest rate makes debt look far more dangerous than it is.

**Confusing $r$ with the policy rate.** $r$ is the average rate on all existing debt. A central-bank rate rise reaches it gradually, as old loans come due and are rolled over at new rates. Debt that comes due soon reprices faster.

**Foreign-currency debt.** If the local currency depreciates, the same dollar debt costs more local money. The formula above misses this jump. Argentina's public debt went from roughly half of GDP at the end of 2001 to well over 100% a year later, largely because its peg broke and much of the debt was in dollars.

**Debt added outside the budget balance.** If a government takes on bank losses, debt can jump without appearing in that year's primary balance.

**Treating $r$, $g$ and $pb$ as independent.** Suppose debt is 150, GDP is 100, $r = g = 3\%$ and $pb = 0$, so the ratio would hold at 150%. The government now cuts spending by 1. Assume taxes take 40% of GDP.

| Assumed spending multiplier | GDP next year | Improvement in $PB$ | Next ratio |
| --- | --- | --- | --- |
| 1.5 | $103 - 1.5 = 101.5$ | $1 - 0.6 = 0.4$ | about 151.8% |
| 0.5 | $103 - 0.5 = 102.5$ | $1 - 0.2 = 0.8$ | just under 150% |

A spending cut can raise or lower the ratio in the first year, depending on how strongly GDP responds. This one-year illustration does not settle the longer-run effect.

**Reading "stable" as "safe".** A flat ratio does not guarantee that lenders will keep rolling the debt over. Currency and central-bank backstop arrangements still matter.

**Copying household logic.**

|  | Typical household | Government |
| --- | --- | --- |
| Time horizon | Usually expected to repay within a lifetime | Can roll debt over indefinitely while lenders are willing |
| Income | Cannot make others pay it | Can tax |
| Money | Cannot issue it | Can, if it controls its own currency |
| Effect of cutting spending | Too small to move national income | Can lower GDP and its own tax revenue |

These powers are real but limited. Taxing has economic and political limits, money creation can cause inflation, and it cannot directly create the foreign currency needed for foreign-currency debt.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> Debt is 270. GDP is 300 this year and 312 next year. The interest rate on the debt is 6% (nominal). The government runs a primary surplus of 1% of next year's GDP.
>
> Find next year's debt ratio and the ratio-stabilizing primary balance. A minister says, "Real growth is only 1%, so the gap between interest and growth is 5 points." Evaluate that claim.

> [!check]- Answer & Why
>
> - Starting ratio: $270/300 = 90\%$. Nominal $g = 312/300 - 1 = 4\%$.
> - Interest is $16.2$ and $PB = 3.12$.
> - $D_{next} = 270 + 16.2 - 3.12 = 283.08$.
> - $d_{next} = 283.08/312 \approx 90.7\%$, so it is **rising despite a primary surplus**.
> - $pb^* = 0.90 \times 0.02/1.04 \approx 1.7\%$.
>
> The minister is wrong because he subtracted real growth from a nominal rate. The consistent nominal gap is $6 - 4 = 2$ points.

> [!question] 2. Transfer: a peg breaks  
> A country's debt ratio is 60%, and 70% of that debt is in dollars. Its peg breaks and the local price of a dollar rises 50% at the start of the year. Inflation helps push nominal GDP up 20%. The interest rate on all the debt is 8%, and the primary surplus is 2% of next year's GDP.
>
> Since $g$ is far above $r$ and there is a surplus, does the ratio fall?

> [!check]- Answer & Why  
> **No, it rises to about 70.9%.** Take starting GDP as 100.
>
> - Revalue first: dollar debt goes from $42$ to $63$. With $18$ of local debt, the total is $81$.
> - Add interest and subtract the surplus: $81 \times 1.08 - 0.02 \times 120 = 85.08$.
> - Divide by new GDP: $85.08/120 = 70.9\%$.
>
> Without the revaluation, the ratio would have fallen to 52%. A favourable $r - g$ was overwhelmed by the balance-sheet effect of depreciation. Inflation does not erode dollar debt the way it erodes fixed-rate local-currency debt.

> [!question] 3. Transfer: a central-bank decision  
> A central bank raises its policy rate by 4 points. Public debt is 100% of GDP, in local currency. A quarter of it comes due each year, and the rest has fixed rates. Assume new borrowing rates rise by the full 4 points and stay there. What happens to the government's $r$ and to $pb^*$, holding $g$ fixed?

> [!check]- Answer & Why  
> In year one, only a quarter reprices, so average $r$ rises about **1 point**. $pb^*$ rises by about 1% of GDP (slightly less after dividing by $1+g$). After four years the whole debt has repriced, so the increase is about **4 points** of GDP.
>
> The delay comes from rollover. "Holding $g$ fixed" is a simplification: tightening usually slows spending and may lower $g$ for a time, which would raise $pb^*$ further.

### Retention Anchors

**Decision triggers**

- "Debt is at a record high in money terms": divide by GDP first.
- "The government has a deficit": separate the primary balance from interest, then compare with $pb^*$.
- "Rates went up": ask how much debt reprices, and when.
- "The currency fell": ask what currency the debt is in.

**Invariants**

$$
d_{next} = d\,\frac{1+r}{1+g} - pb \qquad\qquad pb^* = d\,\frac{r-g}{1+g}
$$

For small rates, the change in the ratio is roughly $(r-g)\,d - pb$. With very high inflation, use the exact formula.

**Error traps**

- "Debt must shrink in money terms for the burden to fall." The US example shows otherwise.
- "Any deficit raises the ratio." It depends on the size of the deficit relative to debt and growth.
- "A primary surplus guarantees a falling ratio." A large enough $r - g$ or a revaluation can outweigh it.
- Never pair a real rate with a nominal one.

**Next:** this unit treated $r$ as given. The next one looks at what happens when it moves sharply, using the euro area in 2010–12 and UK government borrowing in 2022.

## Debt Spirals: Euro Crisis 2010–12 and UK Gilts 2022

## Debt Spirals: Euro Crisis 2010–12 and UK Gilts 2022

### Advance Organizer

You already know how a government's debt ratio moves. This unit shows how **market reactions can change that arithmetic**, sometimes within days.

Three refreshers:

- **SVB 2023:** selling assets whose market value has fallen can turn a cash shortage into a solvency problem.
- **Quantitative easing and tightening:** a central bank can buy bonds by creating reserves, or shrink its bond holdings.
- **Debt dynamics:** the debt ratio tends to rise when the interest rate exceeds growth, unless the primary surplus (the budget surplus before interest) is large enough.

Four words you need:

| Word | Plain meaning |
| --- | --- |
| **Bond** | A tradable IOU: it promises set payments on set dates |
| **Yield** | The yearly return a buyer gets at today's price, in effect the market interest rate on that IOU |
| **Gilt** | A UK government bond |
| **Basis point** | One hundredth of a percentage point, so 100 basis points = 1 point |

### Entry Prediction

> [!question] Commit before reading on  
> It is early 2011. Two governments are running large budget deficits.
>
> - **Country A:** government debt of 72% of GDP. It borrows in a currency that its own central bank cannot create at will.
> - **Country B:** government debt of 89% of GDP. It borrows in a currency that its own central bank issues.
>
> Which pays the higher interest rate on 10-year bonds, and why?

> [!check]- Answer & Why  
> **Country A pays more.** A is Spain and B is the UK. UK debt stood at 89% of GDP against Spain's 72%, yet in early 2011 Spain's 10-year yield was about 200 basis points higher.  
> [tchpc.tcd.ie](https://ojs.tchpc.tcd.ie/index.php/esr/article/view/52/45)[cdn.ceps.eu](https://cdn.ceps.eu/wp-content/uploads/2011/05/WD%20346%20De%20Grauwe%20on%20Eurozone%20Governance.pdf)  
> One leading explanation, from the economist Paul De Grauwe, is that lenders to Spain had to ask whether the cash would be there when bonds fell due. Lenders to the UK knew the Bank of England could supply pounds. The two countries differed in other ways too (Spain had a housing bust and very high unemployment), so this is not a controlled experiment.
>
> If you picked B because it owed more, keep that instinct. Debt size matters, but it is not the whole story.

### Intuition to Formalism

#### Episode 1: UK gilts, September 2022

On 23 September 2022 the UK government announced large tax cuts, to be paid for by borrowing. Lenders demanded higher yields. By 28 September, the 30-year gilt yield had risen 130 basis points in three trading days. [bankofengland](https://www.bankofengland.co.uk/quarterly-bulletin/2023/2023/financial-stability-buy-sell-tools-a-gilt-market-case-study)

**Step 1: why a higher yield means a lower price.** Take a simplified bond that pays £100 once, in 30 years. Its price today is that £100 discounted by the yield. The yields here are illustrative.

| Yield | Price today |
| --- | --- |
| 3.7% | $100 / 1.037^{30} \approx 33.6$ pounds |
| 5.0% | $100 / 1.05^{30} \approx 23.1$ pounds |

A rise of 1.3 points cuts the price by about **31%**. The promised £100 has not changed. Buyers now insist on a higher return, so they pay less today. Long-dated bonds swing the most because the discounting repeats over many years.

**Step 2: who was exposed.** Many UK pension schemes used **liability-driven investment (LDI)** funds. These funds held gilts so that their assets would move in line with the pensions owed in the distant future. Many used **leverage**, meaning borrowed money on top of their own, with the gilts pledged as **collateral** (security the lender can seize).

**Step 3: worked example of one fund** (toy numbers, rounded).

|  | Start | Gilts fall 30% | After forced sale |
| --- | --- | --- | --- |
| Gilts held (asset) | 100 | 70 | 25 |
| Borrowed (liability) | 60 | 60 | 15 |
| Net worth | 40 | 10 | 10 |
| Assets ÷ net worth | 2.5 | 7.0 | 2.5 |

- The whole loss of 30 comes out of net worth, because the debt does not shrink when the collateral does.
- The lender now has a thin safety cushion and issues a **margin call**: a demand for more cash or collateral, quickly.
- With no fresh money, the fund gets back to 2.5 by selling 45 of its remaining 70 and repaying 45 of debt.

**Step 4: close the loop.** One fund selling is harmless. Many funds selling the same long gilts at once pushes the price down again, which triggers new margin calls. This is **forced selling**: selling because you must, not because you think the price is right.

```mermaid
flowchart TD
    A["Tax-cut plan surprises lenders"] --> B["Gilt yields up, gilt prices down"]
    B --> C["Leveraged funds lose net worth"]
    C --> D["Margin calls demand cash now"]
    D --> E["Funds sell gilts fast"]
    E -->|"pushes price down again"| B
    F["Bank of England buys temporarily"] -.->|"gives sales somewhere to go"| E
```

The Bank of England describes distressed forced selling by LDI funds producing fire-sale dynamics (a fire sale is dumping assets at knock-down prices). Its staff estimate that, before it stepped in, these investors faced about £66 billion in margin calls of one particular type (called variation margin). [bankofengland](https://www.bankofengland.co.uk/quarterly-bulletin/2023/2023/financial-stability-buy-sell-tools-a-gilt-market-case-study)[bankunderground](https://bankunderground.co.uk/2023/07/18/lifting-the-lid-on-a-liquidity-crisis)

> [!question] Faded step: you finish it  
> A fund holds 120 of gilts, funded by 90 of borrowing and 30 of its own money. Gilts fall 20%. It has no fresh cash and wants its original ratio of assets to net worth back. How much must it sell?

> [!check]- Answer & Why  
> Original ratio: $120 / 30 = 4$.  
> After the fall, assets are $96$, debt is still $90$, and net worth is $6$.  
> Target assets are $4 \times 6 = 24$, so it must sell $96 - 24 = 72$, which is three quarters of what is left.
>
> **Why so violent?** Higher starting leverage means a smaller fall destroys a larger share of net worth. A 20% price fall wiped out 80% of this fund's own money.

**How it was broken.** On 28 September the Bank offered to buy long-dated gilts. The 30-year yield fell by more than 100 basis points that day. It drifted back up in the following days, while concerns about the government's budget plans remained unaddressed. In all the Bank bought £19.3 billion between 28 September and 14 October. The government then replaced its finance minister and reversed most of the tax cuts. The central bank bought **time**; it did not repair the budget plan. [committees.parliament.uk +2](https://committees.parliament.uk/publications/30136/documents/174584/default)

#### Episode 2: the euro area, 2010–12

The spark was Greece. In late 2009 it revealed a budget deficit of 12.7% of GDP, more than double the earlier figure. Lenders then began asking who else might not repay. Ireland and Portugal lost affordable market access, and by 2011–12 the fear had reached Spain and Italy, whose 10-year yields at times exceeded 7%. [rpc.cfainstitute.org](https://rpc.cfainstitute.org/blogs/enterprising-investor/2011/european-sovereign-debt-crisis-overview-analysis-and-timeline-of-major-events?page=4)

**The price of fear.** A **risk premium** is the extra yield lenders demand above a safe rate to cover the chance of not being paid in full. In the euro area it was usually read as the **spread**: a country's yield minus Germany's.

**Worked example.** The safe one-year rate is 2%. Lenders see a 4% chance of default, in which case they lose half of everything due. What yield $y$ makes them expect to do as well as on the safe bond?

1. Expected share received: $1 - (0.04 \times 0.5) = 0.98$.
2. Set expected payoffs equal: $0.98 \times (1+y) = 1.02$.
3. Solve: $y = 1.02/0.98 - 1 \approx 4.08\%$.

The premium is about **2.1 points**. Real premiums also pay for bearing uncertainty and for the difficulty of selling in a panic.

**Why the premium can prove itself right.** Governments rarely repay all their debt from savings. They **roll it over**, borrowing anew to repay what falls due. So a higher yield gradually becomes a higher interest bill.

Take a toy government with debt of 90% of GDP and nominal GDP growth of 3%. Assume the largest primary surplus its voters will sustain is 2% of GDP. The surplus needed to hold the debt ratio steady is roughly $(r-g) \times d$, where $r$ is the interest rate, $g$ is growth and $d$ is the debt ratio.

| Lenders' mood | Interest rate once rolled over | Surplus needed | Can it deliver? | Outcome |
| --- | --- | --- | --- | --- |
| Calm | 3% | $(0.03-0.03) \times 0.9 = 0$ | Yes | Repays, so calm was justified |
| Fearful | 7% | $(0.07-0.03) \times 0.9 = 3.6\%$ of GDP | No | Defaults, so fear was justified |

The government and its starting debt are identical in both rows. Only lenders' belief differs. This is a **self-fulfilling rollover crisis**: fear of non-payment raises the cost of rolling over until non-payment becomes likely.

The damage is not instant. If one sixth of the debt rolls over each year, the average rate in year one rises only to about 3.7%. But lenders look ahead, and short-term debt speeds everything up.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 700 230" role="img" style="max-width:100%;height:auto;font-family:sans-serif">  
<title>Interest-rate danger line (svg_diagram)</title>  
<text x="350" y="20" text-anchor="middle" font-size="15" fill="currentColor">Where the interest rate sits decides the outcome (svg_diagram)</text>  
<rect x="60" y="90" width="320" height="40" fill="`#2e9e6b`" opacity="0.3" />  
<rect x="380" y="90" width="260" height="40" fill="`#d9534f`" opacity="0.3" />  
<line x1="60" y1="130" x2="640" y2="130" stroke="currentColor" stroke-width="2" />  
<line x1="380" y1="65" x2="380" y2="145" stroke="currentColor" stroke-width="2" stroke-dasharray="5 4" />  
<text x="380" y="58" text-anchor="middle" font-size="13" fill="currentColor">Tipping rate 5.2%</text>  
<circle cx="160" cy="110" r="8" fill="currentColor" />  
<text x="160" y="165" text-anchor="middle" font-size="13" fill="currentColor">Calm: 3%</text>  
<circle cx="560" cy="110" r="8" fill="currentColor" />  
<text x="560" y="165" text-anchor="middle" font-size="13" fill="currentColor">Fearful: 7%</text>  
<text x="240" y="85" text-anchor="middle" font-size="13" fill="currentColor">Debt can be carried</text>  
<text x="500" y="85" text-anchor="middle" font-size="13" fill="currentColor">Debt ratio keeps rising</text>  
<text x="350" y="205" text-anchor="middle" font-size="13" fill="currentColor">A credible backstop aims to keep the rate left of the dashed line</text>  
</svg>

**The second loop: banks and government.** Euro-area banks held many bonds of their own government. Toy bank: 80 of loans, 20 of government bonds, and 6 of capital. If the bonds lose 15% of their value and the loss is counted, capital drops from 6 to 3.

A bank does not simply pass deposits along to borrowers: lending creates deposits, and **capital** limits how much risk the bank can carry. So the bank cuts lending. The economy weakens, tax revenue falls, and the government may have to rescue the bank with more borrowing. Yields rise again. This two-way trap is a **doom loop**.

```mermaid
flowchart TD
    Y["Government yield rises"] --> I["Rollover costs more"]
    I --> W["Debt outlook worsens"]
    W --> Y
    Y --> P["Banks' government bonds lose value"]
    P --> K["Bank capital shrinks"]
    K --> L["Less lending, possible bailout"]
    L --> W
```

#### The invariant rule

> **A spiral exists when a fall in the price of a debt causes actions, or costs, that push that price down further.**

For the government loop, there is a tipping rate $r^*$. Let $s_{max}$ be the largest primary surplus the government can sustain:

$$
r^* = g + \frac{s_{max}}{d}
$$

In the toy case, $r^* = 0.03 + 0.02/0.9 \approx 5.2\%$. This is a teaching model: in reality nobody knows $s_{max}$ or future growth precisely.

| Situation | Meaning |
| --- | --- |
| Even the fearful rate is below $r^*$ | Robust: fear cannot sink it |
| Calm rate below $r^*$, fearful rate above | **Vulnerable**: either outcome is possible |
| Even the calm rate is above $r^*$ | Unsustainable: calming markets is not enough |

> [!question] Faded step  
> Debt is 120% of GDP, nominal growth 2%, maximum surplus 3% of GDP. The calm rate is 2% and the fearful rate 6%. Find $r^*$ and say which row applies.

> [!check]- Answer & Why  
> $r^* = 0.02 + 0.03/1.2 = 0.045$, or 4.5%.  
> Since $2\% < 4.5\% < 6\%$, it is **vulnerable**. A backstop that credibly keeps borrowing costs below 4.5% can select the good outcome. If the calm rate were 5%, the same promise could not work without the central bank or someone else absorbing a continuing gap.

### First-Principles Mechanism & Misconceptions

#### Why a central bank can break the loop

A private buyer can run out of money, and fears losing it. A central bank can create reserves in **its own currency** without a fixed limit. If everyone believes it will buy, holders have less reason to race for the exit.

That is why words can work. On 26 July 2012 the European Central Bank (ECB) president, Mario Draghi, signalled that the bank would do what was needed to save the euro. A bond-buying programme called Outright Monetary Transactions (OMT) followed. Spanish and Italian yields fell substantially, and OMT brought spreads down without a single euro being spent under it. [cepr](https://cepr.org/index%2ephp/voxeu/columns/saving-euro-self-fulfilling-crisis-and-draghi-put)[cepr](https://cepr.org/article/how-did-ecb-save-eurozone-without-spending-single-euro)

#### What it costs

| Cost or limit | Why it arises |
| --- | --- |
| **Clash with inflation control** | Buying bonds pushes yields down while the bank may be trying to tighten. In 2022 the Bank of England was raising its policy rate, and it delayed planned bond sales |
| **Weaker discipline** | A borrower or fund expecting rescue may take more risk (often called **moral hazard**) |
| **Losses and who bears them** | Bought bonds can fall further; in a currency union, members share that exposure |
| **Strings and politics** | OMT was open only to governments that accepted agreed budget and reform commitments, and it was contested in law and politics |
| **No cure for bad arithmetic** | Buying cannot make an unpayable debt payable without shifting the loss to someone |

The Bank of England limited these costs by making its purchases temporary and narrow. It completed selling the £19.3 billion back in January 2023. [bankofengland](https://www.bankofengland.co.uk/news/2023/january/boe-completes-unwind-of-recent-financial-stability-gilt-purchases)

#### Misconception 1: "Markets only turn on governments that are already insolvent"

> [!question] Predict  
> Before the 2008 crisis, did Spain and Ireland have high or low government debt compared with Germany?

> [!check]- Answer & Why  
> **Low.** In 2007 Spain's debt was roughly 36% of GDP and Ireland's roughly 25%, against more than 60% for Germany.

**Refute.** Low starting debt did not protect them. Their weaknesses were hidden in property booms and banks. De Grauwe and Ji also found that much of the 2010–11 rise in several countries' spreads was not explained by rising debt ratios, but by negative market sentiment. [lirias.kuleuven.be](https://lirias.kuleuven.be/retrieve/cf3530bb-e3b3-4e23-a3ff-23d86f5e778d)

**Repair.** Markets can turn on a government that is **solvent at calm rates but not at panic rates**. Fear does not strike at random: it targets weak spots such as large rollover needs, fragile banks or poor growth. Greece shows the other side, where the underlying finances were themselves badly broken.

Spain had also run a current account deficit of nearly 10% of GDP before the crisis. A deficit is not itself a loss, since it can fund useful investment. The risk lay in relying on foreign lenders to keep lending.

#### Misconception 2: "Borrowing in your own currency rules out market turmoil"

> [!question] Predict  
> The UK borrows in pounds, and its central bank creates pounds. What could still go wrong in a sell-off?

> [!check]- Answer & Why  
> Prices can still crash, leveraged holders can still be forced to sell, and the exchange rate can fall. In September 2022 the pound hit a record low of about 1.03 against the dollar. [suerf](https://www.suerf.org/wp-content/uploads/2024/02/SUERF-Policy-Brief-790_Chen-Kemp.pdf)

**Refute.** The UK was not about to run out of pounds, yet its bond market seized up.

**Repair.** Your own currency greatly reduces the risk of being **unable to pay**. It does not remove the risk of **falling prices**, higher borrowing costs, a weaker currency or inflation. It gives you a tool, and using that tool has a price.

**Why this is not household debt.** A household cannot tax, create money or expect to roll over debt indefinitely. A government may do all three. A euro-area government can tax, but it cannot create euros on its own authority, which puts it closer to a country holding a very hard currency peg.

### Contrasting Cases

| Case | What started the pressure | What amplified it | Could a central-bank promise help? |
| --- | --- | --- | --- |
| **UK gilts 2022** | Surprise borrowing plan | Leveraged funds forced to sell | Yes, for the market seizure; not for the budget plan |
| **Spain and Italy 2011–12** | Spreading default fear | Rollover costs and bank holdings | Yes, strongly, once the ECB committed |
| **Greece 2010–12** | Revealed deficits and heavy debt | Recession, rising yields, weak banks | Only partly; the underlying gap remained |
| **Not a spiral: orderly rate rises** | Central bank raises its policy rate to fight inflation | Nothing feeds back; holders adjust without fire sales | No rescue needed; lower prices are part of tightening |

The last row is the key non-example. **A falling bond price alone is not a spiral.** Look for the arrow that runs back to the price.

To apply this to a new episode, ask four questions:

1. **Loop:** who is forced to sell, or forced to borrow again at the new rate?
2. **Cash or value:** would they be sound at calm prices?
3. **Currency:** can a central bank create what is owed, and will it?
4. **Price of rescue:** what happens to inflation control, incentives and loss-bearing?

### Exit Check

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Explain in four or five causal links how a rise in gilt yields fed on itself in 2022.

> [!check]- Answer & Why  
> Higher yields → lower gilt prices → leveraged funds' net worth shrinks → margin calls → forced gilt sales → still lower prices and higher yields.
>
> The link people miss is leverage. Without borrowed money and collateral calls, a holder could simply wait, and the loss would not force a sale.

> [!question] 2. Discrimination  
> Which of these is most clearly a spiral, and why?
>
> - (a) Yields rise 1 point as lenders expect higher inflation. Holders have no borrowing and do nothing.
> - (b) A government's yield rises, its banks lose capital on its bonds, and it must borrow to rescue them.
> - (c) A government announces that it will borrow less, and bond prices rise.

> [!check]- Answer & Why  
> **(b).** The fall in bond prices creates more government borrowing, which pressures prices again.  
> (a) is a one-time repricing with no feedback, although it could start a spiral if someone were leveraged.  
> (c) moves prices the other way and shows no self-reinforcing step.

> [!question] 3. Novel transfer  
> Lorvia is an invented country with its own currency and central bank. Most of its government debt is in US dollars and falls due within a year. Its foreign-exchange reserves cover a third of that amount. Lenders suddenly refuse to roll over. Can the central bank end this the way the ECB's promise did? Name one cost of trying to fill the gap by creating local currency.

> [!check]- Answer & Why  
> **Not by the same means.** The central bank cannot create dollars. Its credible firepower is limited to reserves and any dollars it can borrow, and they fall well short, so each lender has a reason to get out first.
>
> Creating local currency and swapping it for dollars tends to weaken the exchange rate. That raises the local-currency burden of the dollar debt and can push up inflation through import prices. Having "its own currency" helps far less when the debt is not in that currency.

> [!question] 4. Spiral link: IOUs and transmission  
> (i) Why does short-term debt make a self-fulfilling crisis more likely?  
> (ii) Name two routes by which the UK gilt shock could reach households or prices.

> [!check]- Answer & Why  
> (i) More debt must be rolled over soon, so higher rates reach the interest bill faster and a refusal to lend creates an immediate cash need. This is the rollover and default link from your first look at IOUs.
>
> (ii) Any two:
>
> - **Borrowing costs:** higher gilt yields raise mortgage and business loan rates.
> - **Asset prices:** lower bond values reduce wealth and collateral.
> - **Bank credit:** uncertainty and losses make lenders tighten.
> - **Exchange rate:** a weaker pound raises import prices.
>
> Note the tension: higher loan rates restrain spending, while a weaker pound adds to inflation.

### Retention Anchors

**Primitives**

- **Risk premium:** extra yield for the chance of not being paid in full, among other risks.
- **Self-fulfilling rollover crisis:** fear raises rates enough to make the feared default likely.
- **Forced selling and doom loops:** a price fall triggers actions that push the price down again.

**Causal edges**

- Yield up → existing bond price down.
- Price down + leverage → margin call → forced sale → price down.
- Yield up → dearer rollover → weaker debt outlook → yield up.
- Government bonds down → bank capital down → less credit or a bailout → weaker public finances.
- Credible buyer in the right currency → less reason to flee → loop can stop.

**Refuted**

- "Only insolvent governments get attacked." A solvent but vulnerable one can be pushed over.
- "Own currency means no turmoil." It eases the cash problem, not price, exchange-rate or inflation risk.
- "A central bank can fix anything." It can stop a panic; it cannot repair bad arithmetic for free.

## IMF Programs: Financing Versus Adjustment

## IMF Programs: Financing Versus Adjustment

### Advance Organizer

You have seen a country run short of foreign currency, and debt fears feed on themselves. This unit asks what happens next, when the government calls the International Monetary Fund (IMF), an institution owned by its member countries that lends to members in external payment trouble.

Three ideas carry over:

- **Multiplier and paradox of thrift:** one party's spending is another's income, so a spending cut can lower total output by more than the cut itself.
- **Sri Lanka 2022:** when foreign-exchange reserves run out, a country struggles to pay for both imports and foreign debt.
- **Euro crisis and UK gilts:** fear can raise borrowing costs or force asset sales, which makes the feared outcome more likely.

**Problem solved:** given a country that cannot pay its bills in foreign currency, you will be able to lay out who provides money, who cuts spending, who takes losses, and what each choice does to output and the debt ratio.

> [!question] Entry Prediction  
> A government's debt equals 100% of GDP (the value of a year's output). To reassure lenders, it cuts spending sharply. One year later, is its debt-to-GDP ratio **certainly lower**, or **could it be higher**? Name the mechanism before opening the answer.

> [!check]- Answer & Why  
> **It could be higher.** The cut can reduce the amount borrowed, but it can also shrink GDP, the bottom of the fraction. A weaker economy also pays less tax, which cancels part of the saving. The result depends on how large these effects are.

### Concrete-to-Abstract Model

#### A grounded case: Sri Lanka

In April 2022, Sri Lanka suspended payments on much of its foreign debt. In March 2023, the IMF's Executive Board approved a 48-month arrangement worth about US$3 billion. [imf](https://www.imf.org/en/News/Articles/2023/03/20/pr2379-imf-executive-board-approves-under-the-new-eff-arrangement-for-sri-lanka)

The money did not come alone. Approval required official bilateral creditors (other governments that had lent to Sri Lanka) to give assurances of debt relief or financing. The program also included restoring debt sustainability, partly through restructuring the debt, and reforms such as energy prices that recover costs. [imf](https://www.imf.org/en/news/articles/2023/03/21/tr032123-transcript-of-sri-lanka-press-briefing)[imf](https://www.imf.org/en/News/Articles/2023/03/21/tr032123-transcript-of-sri-lanka-press-briefing)

This episode contains the three new ideas of the unit.

| New term | Plain meaning |
| --- | --- |
| **IMF lending** | Foreign currency lent to a member country, usually in instalments called **tranches**, to be repaid later |
| **Conditionality** | Policy commitments the borrower agrees to in order to get and keep receiving the loan |
| **Debt restructuring** | Changing the terms of existing debt so the borrower pays less, later, or at a lower interest rate |

On lending, the IMF's main lending account charges market-based interest rates, while some poorer members can borrow on cheaper terms. On conditions, the Board reviews programs periodically to check whether they are on track or need adjusting. A country that misses its commitments may see the next tranche delayed or stopped. [imf](https://imf.org/en/About/Factsheets/IMF-Lending)[imf](https://www.imf.org/en/about/factsheets/sheets/2023/imf-conditionality/index.md)

#### Four ways to deal with the hole

A crisis country has a **foreign-currency gap**: the payments due exceed what it can earn or take from reserves.

```mermaid
flowchart TD
    G["Foreign-currency gap"] --> F["New financing"]
    G --> A["Adjustment"]
    G --> R["Debt restructuring"]
    A --> S["Spending restraint"]
    A --> D["Currency depreciation"]
    F --> F1["Buys time but must be repaid"]
    S --> S1["Imports fall and output can fall"]
    D --> D1["Imports cost more and foreign debt weighs more"]
    R --> R1["Payments shrink or move and creditors lose"]
```

**Adjustment** means changing the economy so that it spends less foreign currency or earns more.

| Choice | Effect on output soon | Effect on debt-to-GDP ratio | Main cost or risk |
| --- | --- | --- | --- |
| New financing | Softens the fall, compared with having no loan | Rises if the loan adds to debt; unchanged at first if it only replaces old debt | Repayment later |
| Spending restraint | Usually lowers it | Can fall or rise | Lost income and jobs |
| Depreciation | Can help exports after a delay; can hurt through heavier debts | Foreign-currency debt rises in local-money terms | Inflation, balance-sheet damage |
| Restructuring | Allows less severe cuts, but losses at banks can restrict credit | Falls if the amount owed is cut | Loss of lender trust |

#### The invariant

For any period:

$$
\text{Gap}=\text{New financing}+\text{Adjustment}+\text{Debt relief}
$$

The gap has to be closed somehow. If one term gets smaller, the others must get larger. Without a loan or relief, adjustment has to do all the work, often through an abrupt collapse in imports.

### Worked → Faded Practice + Misconception Repair

#### Worked Example A: closing the gap

The following country, K, is invented, and its numbers are chosen for easy arithmetic. Amounts are in billions of US dollars for one year.

**Step 1: add the payments due.** Imports are 18 and foreign debt payments are 6, for a total of 24.  
*Why:* both need foreign currency, so they compete for the same supply.

**Step 2: add what is available.** Export and other earnings are 15 and usable reserves are 1, for a total of 16.  
*Why:* reserves kept back as a minimum safety buffer are not counted as usable.

**Step 3: find the gap.**

$$
24-16=8
$$

**Step 4: allocate it.**

| Source of closure | Amount |
| --- | --- |
| First-year IMF tranche | 1 |
| Other official lenders | 2 |
| Creditors postpone payments | 3 |
| Adjustment (fewer imports or more earnings) | 2 |
| **Total** | **8** |

*Why this matters:* the IMF supplies only 1 of the 8. Its program can still matter more than that number suggests, if its conditions persuade others to lend or grant relief. That persuasion is not guaranteed.

#### Worked Example B: austerity and the debt ratio

**Austerity** means raising taxes or cutting spending to shrink a budget deficit. It is the government budget lever you met earlier, pulled to reduce demand.

K starts with GDP of 100 and debt of 100, both now in local-money units. The interest rate is 5%, prices are flat, and the **primary balance** (revenue minus spending, excluding interest) is zero.

**With no policy change**, debt becomes 105 and GDP stays at 100, so the ratio is **105%**.

Now K cuts spending by 4. Assume a multiplier of 1.5 and that each 1 unit of lost output loses 0.25 units of tax.

**Step 1: output.** It falls by $1.5\times4=6$, to 94.  
*Why:* the cut removes income, and the people who lose it then spend less.

**Step 2: primary balance.** Tax revenue falls by $0.25\times6=1.5$, so the balance improves by $4-1.5=2.5$.  
*Why:* a government's cuts reduce its own tax base. This is one reason a government is not like a household, whose cutbacks barely affect its own salary.

**Step 3: debt.**

$$
100+5-2.5=102.5
$$

**Step 4: ratio.**

$$
\frac{102.5}{94}\approx109.0\%
$$

Debt is lower than it would have been (102.5 instead of 105), yet the **ratio is higher** (109.0% instead of 105%).

```mermaid
flowchart LR
    C["Spending cut"] --> B["Less new borrowing"]
    C --> Y["Lower output"]
    Y --> T["Lower tax revenue"]
    T -->|"offsets part of"| B
    B -->|"pushes down"| R["Debt-to-GDP ratio"]
    Y -->|"pushes up"| R
```

#### The second year, and why assumptions matter

Keep the spending cut in place for a second year.

| Path | Year 2 debt | Year 2 GDP | Ratio |
| --- | --- | --- | --- |
| No cut | 110.25 | 100 | 110.3% |
| Cut, output fully recovers | $102.5\times1.05-4=103.6$ | 100 | 103.6% |
| Cut, output stays low | $102.5\times1.05-2.5=105.1$ | 94 | 111.8% |

The same cut can leave the ratio lower or higher than doing nothing. Much depends on whether output comes back.

With a multiplier of 0.5 instead, year 1 gives GDP of 98, debt of 101.5 and a ratio of about 103.6%, which is **below** 105%.

> [!question] Faded Step: restructuring, then depreciation  
> Start from the high-multiplier year 1: debt 102.5 and GDP 94.
>
> 1. Creditors cancel 20 units of debt. What is the new ratio?
> 2. Then half of the remaining debt turns out to be in foreign currency, and the currency depreciates so that each foreign unit costs 20% more local money. Hold GDP in local money at 94. What is the ratio now?

> [!check]- Answer & Why
>
> 1. Debt is $102.5-20=82.5$, so the ratio is $82.5/94\approx87.8\%$. Cancelling debt lowers the top of the fraction directly.
> 2. The foreign part is $41.25\times1.2=49.5$. Total debt is $41.25+49.5=90.75$, so the ratio is $90.75/94\approx96.5\%$. Depreciation took back much of the relief, because the government's taxes are in local money while part of its debt is not.
>
> Holding GDP fixed isolates this one effect. In a real episode, GDP and prices would also move.

#### Misconception repair 1: "An IMF loan is a gift that removes the debt problem"

It is a loan. For Sri Lanka's type of arrangement, repayment periods run from 4.5 to 10 years. Borrowing to get through this year adds a claim that must be paid later. [imf](https://www.imf.org/en/News/Articles/2023/03/21/tr032123-transcript-of-sri-lanka-press-briefing)

What the loan can do is buy time. That helps a lot if the country is **illiquid** (able to pay eventually, but short of cash now). If the debt is **unsustainable** (unlikely to be repaid under realistic policies), more lending alone postpones the problem. The IMF's own policy holds that lending into unsustainable public debt would fail to restore the country's external position unless steps are taken to make the debt sustainable. That is why restructuring can be part of a program. [imf](https://www.imf.org/-/media/files/publications/pp/2024/english/ppea2024053.pdf)

#### Misconception repair 2: "Austerity always lowers the debt ratio quickly"

Example B shows why "always" and "quickly" are wrong. Evidence from the euro-area crisis period points the same way. An IMF research paper by Blanchard and Leigh found that larger planned budget tightening in advanced economies went with weaker growth than forecast, suggesting multipliers had been underestimated. The pattern was strongest early in the crisis and weakened later. A later study of 2013–2018 EU forecasts concluded that forecasters were by then overestimating multipliers. [imf](https://www.imf.org/en/publications/wp/issues/2016/12/31/growth-forecast-errors-and-fiscal-multipliers-40200/index.md)[link.springer.com](https://link.springer.com/content/pdf/10.1007/s10290-021-00428-z.pdf)

So multiplier size depends on conditions. It tends to be larger when there is much unused capacity and no interest-rate cut or depreciation offsets the lost demand. It tends to be smaller when those offsets work.

The case for restraint still has force. A government that cannot borrow must close its deficit somehow, and a believable plan may lower the **risk premium** (the extra interest lenders demand for danger). The open question is usually how fast, and with what financing and relief.

#### The other levers have costs too

- **Depreciation** shifts spending toward home goods and helps exporters. It also raises import prices and makes foreign-currency debts heavier. Argentina in 2001 lacked this lever while its one-to-one dollar peg held, so pressure fell on wages, prices, jobs and output until the arrangement broke.
- **Restructuring** can hit domestic banks that hold government bonds. Their losses reduce bank capital, which limits their ability to make new loans. New lending creates deposits, so weaker lending also slows money growth.
- **A smaller trade deficit** is not automatically a success. A deficit is not in itself a loss, and one that shrinks because people can no longer afford imports reflects hardship. The danger is relying on foreign funds that can suddenly stop.

### Exit Check (Production & Transfer)

> [!question] Causal explanation  
> Two countries make spending cuts of the same size relative to GDP. After one year, the debt ratio falls in one and rises in the other. Explain how this can happen, using at least two causes.

> [!check]- Answer & Why  
> A strong answer traces both parts of the fraction:
>
> - **Multiplier:** where it is larger, GDP falls more, shrinking the bottom of the fraction.
> - **Tax response:** where revenue falls sharply with output, less of the cut becomes reduced borrowing.
> - **Offsets:** lower interest rates or higher exports in one country can protect output.
> - **Starting debt:** with a high ratio, a given percentage fall in GDP raises the ratio by more points.
> - **Borrowing costs and currency:** a change in the risk premium or exchange rate alters interest payments or the value of foreign-currency debt.

> [!question] New application: Country M  
> Country M exports copper, and the copper price has collapsed. This year, in billions of dollars, imports are 30 and foreign debt payments are 10. Export earnings are 26 and usable reserves are 2.
>
> The IMF offers a tranche of 2, other governments lend 3, and creditors move 4 of this year's payments to later years without cancelling any debt.
>
> 1. How much adjustment is still needed? How much would be needed with none of the three forms of help?
> 2. A minister says, "The IMF has solved our debt problem." Respond.
> 3. Give one way depreciation helps M and one way it hurts.

> [!check]- Answer & Why
>
> 1. The gap is $(30+10)-(26+2)=12$. Adjustment is $12-2-3-4=3$. With no help it is 12, assuming M still intends to make all its payments. The alternative would be to miss some of them, which is default.
> 2. The problem has been eased, not removed. The 5 in new loans must be repaid, and the 4 postponed is still owed. Debt has not been cancelled. Future tranches also depend on meeting the conditions. If copper stays cheap, the gap can return.
> 3. It can make imports less attractive and improve returns to exporting. It also raises the local-money cost of foreign debt and imported necessities. The export gain may be slow or small, especially if copper is priced in dollars and mines cannot expand output quickly.

### Retention Anchors

**Core primitives**

- **IMF lending** is repayable foreign currency, usually released in tranches.
- **Conditionality** links that money to policy commitments and reviews.
- **Debt restructuring** changes what is paid, when, or at what interest rate.

**Causal edges**

- Gap = new financing + adjustment + debt relief.
- Spending cut → less borrowing, but also possibly lower output → the ratio can move either way.
- Depreciation → possible export gain, along with higher inflation and heavier foreign-currency debt.
- Debt relief → smaller burden, but losses for creditors and possibly for domestic banks.

**Boundary conditions**

- A loan can bridge a cash shortage. By itself it does not repair unsustainable debt.
- Postponing payments helps cash flow now but does not lower the face value of debt.
- The worked numbers are illustrations. Real results depend on multipliers, interest rates, exchange rates, and whether output recovers.

## A Diagnostic Protocol for Any Macro Episode

## A Diagnostic Protocol for Any Macro Episode

### Advance Organizer

**Goal.** You will be able to take a new central-bank decision, inflation shock, currency crisis, or tariff dispute and analyze it from memory in four moves:

1. **Shock classification:** name what moved first and what kind of disturbance it is.
2. **Channel tracing:** follow cause-and-effect links to output, prices, and money crossing the border.
3. **Binding-constraint test:** find the limit that actually restricts what policymakers can do.
4. **Trade-off verdict:** give a judgment, its costs, and the evidence that would change your mind.

A short memory cue is **Classify → Trace → Bind → Judge**.

**What you are building on**

- **Central-bank decisions:** you read one by linking the rate move to the bank's goal, the data, and the risks on both sides.
- **Thailand 1997:** defending a peg (a promised exchange rate) used up reserves, and the later fall of the currency made dollar debts costlier to repay.
- **Import surcharges, 1971 and Ecuador 2015:** an extra charge on imports can partly stand in for a devaluation (a deliberate lowering of the currency's value).
- **IMF programs:** loans buy time (financing), while policy changes shrink the underlying gap (adjustment).

**When to use it.** Use it whenever someone asks, "What is happening, what will it do, and what should be done?"

> [!question] Entry Prediction  
> Two countries both have 9% inflation, and both central banks raise their interest rate by 2 percentage points.
>
> - **Country A** has a spending boom, a floating currency (its price is set mainly by the market), and debts in its own currency.
> - **Country B** is running out of foreign currency, and its government owes large dollar debts that are due soon.
>
> An analyst draws one diagram for both: higher rates reduce spending, so inflation falls. Where does this go wrong?

> [!check]- Answer & Why  
> The diagram may describe much of Country A. It misses the main problem in Country B.
>
> Country B needs **dollars**. A higher local interest rate may persuade some people to keep local money, but it creates no dollars. It also raises borrowing costs and can weaken borrowers and banks.
>
> The same action can have different results because the first disturbance and the limits differ.

---

### Conceptual Why + Worked Example

#### Why the order matters

```mermaid
flowchart TD
    A["1. CLASSIFY<br/>What moved first?"] --> B["2. TRACE<br/>Through which links?"]
    B --> C["3. BIND<br/>Which limit restricts choice?"]
    C --> D["4. JUDGE<br/>What is gained, lost, uncertain?"]
    D -. "New evidence overturns the judgment" .-> A
```

- **Classify first** because a remedy for too much spending may work badly against costlier imported fuel.
- **Trace next** because you cannot test whether something is affordable until you know which payments and prices change.
- **Test limits before judging** because a sensible-sounding policy may be impossible to carry out.
- **Judge last, and keep it open** because forecasts depend on assumptions that can fail.

#### Step 1 tool: the clues

| First disturbance | Typical early clues |
| --- | --- |
| **Demand shock** (spending changes) | Output and inflation pressure move in the same direction |
| **Supply shock** (cost or ability to produce changes) | Output and inflation pressure move in opposite directions |
| **External-financing shock** (foreigners stop supplying funds, or other foreign-currency inflows collapse) | Reserves or the currency fall; lenders demand more for risk |
| **Trade-policy shock** (tariffs or other barriers change) | Prices of affected imports and trade flows change |
| **Surprise policy decision** | Interest rates, asset prices, or the currency move on the announcement |

If a central-bank decision is a **response**, classify the problem it responds to, then trace the decision itself. Also ask whether the disturbance looks temporary or lasting.

#### Step 3 tool: the limit questions

- **Currency of debts:** must payments be made in money the country cannot create?
- **Reserves:** can available foreign currency cover imports and debt coming due?
- **Exchange-rate system:** with money free to cross borders, a country cannot both hold a peg and set interest rates independently.
- **Domestic limits:** are inflation expectations drifting, or are rates already as low as they can usefully go?
- **Legal limits:** do trade agreements restrict the measure?

A constraint is **binding** if loosening it would change what policymakers could realistically choose.

#### Worked example: Sri Lanka, April 2022

**The episode.** Sri Lanka's central bank held the currency around 200 rupees per US dollar from April 2021 to early March 2022 while reserves kept falling. Then it let the rupee go. In April it raised policy rates by 700 basis points. A basis point is one hundredth of a percentage point, so this was 7 percentage points. [media.odi.org](https://media.odi.org/documents/SRI_LANKA_6_Disinflating_an_economy_in_crisis-_the_case_of_Sri_Lanka.pdf)[imf](https://www.imf.org/-/media/files/publications/cr/2023/english/1lkaea2023001.pdf.md)

**Step 1: Classify.**

This is primarily an **external-financing shock**: the country could no longer obtain enough foreign currency. Earlier tax cuts and the pandemic's hit to tourism had left it exposed.

*Why this choice:* several things happened, so choose the disturbance that explains why action was forced. Rising inflation alone would not explain the reserve loss or missed debt payments.

The numbers support it:

- Usable reserves fell from US$7.6 billion at the end of 2019 to US$1.6 billion at the end of 2021. [imf](https://www.imf.org/-/media/files/publications/cr/2023/english/1lkaea2023001.pdf.md)
- In 2021, goods imports were about US$20.6 billion and goods exports about US$12.5 billion. [dailymirror](https://www.dailymirror.lk/print/business-main/Record-trade-deficit-in-Dec-as-imports-top-US-2bn/245-230954)

**Import cover** is the number of months of imports that reserves could pay for:

$$
\text{Import cover}=\frac{1.6}{20.6/12}\approx 0.9\text{ months (goods only)}
$$

**Step 2: Trace.**

```mermaid
flowchart TD
    F["Foreign currency runs short"] --> R["Rupee falls"]
    R --> P["Imports cost more in rupees"]
    P --> I["Inflation rises"]
    R --> D["Dollar debts cost more in rupees"]
    D --> S["Borrower and government stress"]
    H["Policy rate raised"] --> L["Less borrowing and new lending"]
    L --> Y["Lower spending and output"]
    Y --> E["Less demand pressure on inflation and imports"]
    H --> X["Rupee assets pay more"]
    X --> Z["May slow the rupee's fall"]
```

*Why trace two starting points:* one chain shows the problem, and the other shows the response.

Note the lending link. Banks do not simply hand savers' deposits to borrowers. A new bank loan **creates** a deposit. Higher rates reduce new lending, which slows the creation of deposit money.

The currency link is weaker than it looks. A higher rate attracts holders only if the extra return makes up for expected currency losses and the risk of not being repaid.

**Step 3: Bind.**

The binding constraint is **foreign currency**. The rupee lost about 40% of its dollar value in roughly three months, and external debt payments were suspended on 12 April. [imf](https://www.imf.org/-/media/files/publications/cr/2023/english/1lkaea2023001.pdf.md)

*Why this differs from a household:* a government can tax, issue its own money, and often roll over debt (replace maturing loans with new ones). Sri Lanka could create rupees, but it could not create dollars.

*Why the trade gap is not itself a "loss":* imports are goods received. The difficulty was paying for them and servicing debt once foreign funding dried up.

**Step 4: Judge.**

| Verdict part | Judgment |
| --- | --- |
| **Position** | A large rate rise was defensible but could not resolve the crisis alone |
| **Gain** | Restrains inflation expectations and pressure on the rupee |
| **Cost** | Weaker output and jobs; costlier borrowing for firms and government |
| **Still needed** | Foreign financing, debt restructuring (changed repayment terms), and adjustment |
| **Confidence** | High that rates alone were insufficient; lower on the ideal size |
| **Would revise if** | Data showed credit already collapsing and inflation expectations holding steady, which would favor a smaller rise |

The IMF's board later approved a program of nearly US$3 billion in March 2023. Later events help test an analysis, but they cannot show what a different rate rise would have done. [rappler](https://www.rappler.com/business/timeline-sri-lanka-economic-crisis-2022-2023/)

#### Why one diagram is not enough

Your aggregate demand and supply diagram shows pressure on **output and prices**. It has no place for reserves or dollar debts.

Your balance-of-payments ledger shows **how foreign spending is financed**. In 2021, the current-account deficit widened to US$3.3 billion. That deficit had to be matched by foreign borrowing, asset sales, or reserve use. The ledger alone does not tell you what happens to jobs. [cbsl](https://www.cbsl.gov.lk/sites/default/files/cbslweb_documents/publications/AR_2021_presentation_e.pdf)

Use each picture for the question it can answer.

---

### Faded Example

> [!question] Complete the diagnosis: Bank of England, August 2022  
> **Facts at the time**
>
> - The bank raised its policy rate by 0.5 percentage points to 1.75%. Inflation was 9.4% in June and was forecast to pass 13% late in the year.
> - It also projected a recession starting in the final quarter of 2022.
> - The main new pressure was a jump in energy prices. The pound floated.  
>   [bankofengland](https://www.bankofengland.co.uk/monetary-policy-report/2022/august-2022)[lbc](https://www.lbc.co.uk/article/fed72e88df004475a65797a6e304227e-DWzHPL_2/)  
>   **Step 1: Classify.** The first disturbance is a ______ shock, because ______.
>
> **Step 2: Trace.**  
> Energy costs rise → (A) ______ → inflation rises.  
> Energy bills rise → money left for other purchases (B) ______ → output (C) ______.  
> Policy rate rises → new borrowing and lending (D) ______ → demand pressure falls.
>
> Suppose households expect 5% inflation (an assumed number for practice). The approximate real interest rate on a 1.75% rate is (E) ______.
>
> **Step 3: Bind.** Is the main limit foreign reserves, or keeping inflation expectations tied to the target? Why?
>
> **Step 4: Judge.** State one gain, one cost, your confidence, and one observation that would change your view.

> [!check]- Answer & Why  
> **Classify:** a **supply shock**. Costlier energy pushes inflation up while pushing output down. Whether it is temporary matters, because a central bank may look through a brief price jump.
>
> **Trace:**
>
> - (A) firms' production costs and household energy prices rise
> - (B) falls
> - (C) falls
> - (D) falls, so fewer new deposits are created
> - (E) $1.75\%-5\%=-3.25\%$
>
> A negative real rate means borrowing can still be cheap after allowing for inflation, even after a nominal rise.
>
> **Bind:** expectations and the inflation target. The pound floated, so there was no promised exchange rate to defend with reserves. The risk was that high inflation would feed into wage and price setting.
>
> **Judge (one defensible answer):** raising rates helps prevent lasting inflation, at the cost of a deeper downturn. It cannot produce gas or undo the higher import bill. Confidence is moderate. I would favor less tightening if expected inflation and wage growth fell back quickly, and more if they kept climbing.
>
> **A forecast is conditional.** Actual inflation peaked at 11.1% in October 2022. The statistics office estimated it would have been about 13.8% without the government's cap on household energy bills. Policy and prices changed after August, so a lower peak does not by itself show that the reasoning was poor. [icaew](https://www.icaew.com/insights/viewpoints-on-the-news/2022/nov-2022/uk-inflation-reaches-41year-high)

---

### Boundary Conditions & Failure Modes

The protocol organizes reasoning. It does not supply missing facts.

| Where it can break | Warning sign | What to do |
| --- | --- | --- |
| No clear first disturbance | Early data fit two explanations | State both and name the data that would separate them |
| A usual channel is blocked | Deposits are frozen, or money cannot legally leave | Redraw the arrows to match the rules |
| No national exchange rate | Country uses the dollar or shares a currency | Do not predict a national devaluation |
| Expectations shift | People stop believing the inflation target | Do not assume a price jump will fade |
| Outcome replaces reasoning | "It turned out well, so the analysis was right" | Judge using what was knowable, then learn from what changed |
| Legal and economic questions blur | "This tariff is harmful, so it is illegal" | Give separate economic and legal answers |

**A good verdict is neither certainty nor "it depends."** Compare:

- **Weak:** "Inflation will definitely fall."
- **Also weak:** "Many things could happen."
- **Useful:** "I expect inflation to ease, with moderate confidence. I would change that view if core inflation (which leaves out volatile items such as food and energy) rose for several more months."

---

### Exit Check (Unassisted Problem & Transfer)

Close your notes. Write all four steps before opening either answer.

> [!question] Unassisted problem: Meridia's peg  
> Meridia is a fictional country with a pegged currency and free movement of money across its border.
>
> - Usable reserves: US$6 billion
> - Monthly imports: US$3 billion
> - Foreign-currency debt due within 12 months: US$9 billion
> - Expected current-account deficit over the same period: US$4 billion
> - Foreign lenders have just stopped renewing loans.
> - Unemployment is rising, and many local borrowers have interest rates that change with the policy rate.
>
> The central bank proposes raising its rate from 6% to 20% to defend the peg. Calculate import cover and the 12-month foreign-currency shortfall, assuming no new financing. Then diagnose the decision.

> [!check]- Answer & Why  
> **Calculations**
>
> $$
> \text{Import cover}=6/3=2\text{ months}
> $$
>
>
>
> $$
> \text{Foreign currency needed}=9+4=13\text{ billion}
> $$
>
>
>
> $$
> \text{Shortfall beyond reserves}=13-6=7\text{ billion}
> $$
>
> The units are US dollars. Closing only this shortfall would leave reserves at zero.
>
> **Classify:** an external-financing shock, specifically a sudden stop in lending.
>
> **Trace:** lenders stop renewing → demand for foreign currency exceeds supply → reserves fall → devaluation fears grow. A rate rise may slow money leaving, but it also raises loan payments, cuts new lending and spending, and can raise bad loans.
>
> **Bind:** reserves against foreign-currency payments. The peg with free capital movement also ties interest-rate policy to defending the currency.
>
> **Judge:** a rate rise alone is unlikely to hold the peg. It may buy a little time at a high cost in jobs and borrower health. A credible response needs financing or renegotiated repayments plus adjustment. Letting the currency fall is another route, but it raises import prices and the local-currency cost of foreign debts.
>
> **Would revise if:** lenders firmly agreed to renew most loans and new financing restored an adequate reserve buffer. Then a temporary rate defense would be more credible.

> [!question] Transfer: Oslan's tariff dispute  
> Oslan is a fictional country. Its currency floats, its government borrows in that currency, and reserves cover 10 months of imports. Inflation is 4%, above a 2% target.
>
> Its government puts a new 20% tariff on imported steel and machinery only. It says this will shrink the trade deficit and is allowed under World Trade Organization (WTO) rules for balance-of-payments trouble. A trading partner threatens tariffs on Oslan's farm exports.
>
> Assume the affected goods account, directly and indirectly, for 5% of consumer spending, and 80% of the tariff is passed into prices. Estimate the price effect, apply all four steps to the central bank's next decision, and assess the government's two claims.

> [!check]- Answer & Why  
> **Price estimate**
>
> $$
> 0.20\times0.80\times0.05=0.008=0.8\%
> $$
>
> This is roughly a one-time 0.8% rise in the price level. If it all arrives within a year, annual inflation is temporarily about 0.8 percentage points higher than it otherwise would be.
>
> **Classify:** a trade-policy shock that acts partly like a supply shock because production inputs become costlier.
>
> **Trace**
>
> - Tariff → costlier inputs → higher prices and possibly lower output.
> - Tariff → some buyers switch to local producers, which helps those firms.
> - Retaliation → farm exports and farm incomes fall.
> - Lower demand for foreign currency may strengthen Oslan's currency, offsetting part of the tariff and hurting exporters.
>
> **Bind:** for the central bank, the inflation target and expectations matter most. There is no sign of a foreign-financing limit. For the government, trade commitments are a separate legal limit.
>
> **Judge:** holding the rate while signaling readiness to raise it is defensible if expectations stay stable. This avoids adding to the output loss, but risks letting already high inflation persist. A rise is also defensible if you judge that risk to be greater. I would favor raising it if expectations, wages, or core inflation climbed. Confidence is low to moderate.
>
> **Trade-deficit claim:** uncertain. The current-account balance equals national saving minus investment. A tariff narrows the overall gap only if that difference changes. A smaller deficit with one partner or in one product is not enough. A deficit is also not automatically an economic loss.
>
> **WTO claim:** weak on these facts. The exception is aimed at external payments and reserve problems. Reserves look ample, and a charge limited to two industries looks like industry protection, not a measure to control imports generally. A full legal finding would need more facts.

---

### Retention Anchors

**Decision triggers**

| When you see | Ask first |
| --- | --- |
| Rate decision | What problem is the bank responding to? |
| Inflation jump | Spending, costs, or expectations? Temporary or lasting? |
| Falling reserves or currency | What payments are due, and in which currency? |
| Tariff | Who pays more, who switches, who retaliates? |

**Invariants: checks that apply every time**

- Name the first disturbance before recommending a remedy.
- Give every causal arrow a mechanism.
- Separate what policymakers **want** to do from what they **can** do.
- State who gains, who pays, your confidence, and what would overturn the judgment.

**Error traps**

| Trap | Correction |
| --- | --- |
| "One diagram explains it" | Output, financing, and legal questions need different tools |
| "A good analyst is certain" | Give a clear judgment that can be revised |
| "Banks just lend out deposits" | Bank lending creates deposits, within limits such as capital, borrower demand, and interest rates |
| "A trade deficit is a loss" | Ask what was bought and how it is financed |
| "Government debt is just household debt" | Check taxing, money-issuing, and rollover powers, and the debt's currency |

**Recall sentence:** *What moved, how does it travel, what stops us, and what would prove my judgment wrong?*

**Sources:**

- [IMF country report on Sri Lanka, 2023](https://www.imf.org/-/media/files/publications/cr/2023/english/1lkaea2023001.pdf.md)
- [ODI: Disinflating an economy in crisis, Sri Lanka](https://media.odi.org/documents/SRI_LANKA_6_Disinflating_an_economy_in_crisis-_the_case_of_Sri_Lanka.pdf)
- [Daily Mirror: Sri Lanka's 2021 trade data](https://www.dailymirror.lk/print/business-main/Record-trade-deficit-in-Dec-as-imports-top-US-2bn/245-230954)
- [Central Bank of Sri Lanka: 2021 annual report presentation](https://www.cbsl.gov.lk/sites/default/files/cbslweb_documents/publications/AR_2021_presentation_e.pdf)
- [Rappler: Sri Lanka crisis timeline](https://www.rappler.com/business/timeline-sri-lanka-economic-crisis-2022-2023/)
- [Bank of England: Monetary Policy Report, August 2022](https://www.bankofengland.co.uk/monetary-policy-report/2022/august-2022)
- [LBC: Bank of England recession forecast](https://www.lbc.co.uk/article/fed72e88df004475a65797a6e304227e-DWzHPL_2/)
- [ICAEW: UK inflation, October 2022](https://www.icaew.com/insights/viewpoints-on-the-news/2022/nov-2022/uk-inflation-reaches-41year-high)

## Capstone: Four Unseen Dossiers

## Capstone: Four Unseen Dossiers

### Advance Organizer

**Goal.** Take a central-bank decision, inflation shock, currency crisis or tariff dispute that you have never seen, and write a full evaluation without prompts. A full evaluation says what is happening, how it spreads, what limits the response, and who pays for it.

**Refresher.** The diagnostic protocol from *A Diagnostic Protocol for Any Macro Episode* is to classify the shock, trace its channels, find the binding constraint, and give a trade-off verdict.

This unit adds two ideas.

- **Interacting shocks** are two or more disturbances whose effects meet. Sometimes they push the same variable, so they reinforce or offset each other. Sometimes one changes *how the other works*. A falling currency usually helps exporters. If local firms also owe dollars, the same fall swells their debts and can shrink spending instead.
- **Policy-mix evaluation** means judging all the tools in use *together*: what each one targets, where they work against each other, and who bears each cost. Raising interest rates while cutting taxes is pressing the brake and the accelerator at once.

**When to use this.** Use it whenever something disturbs prices, jobs, payments with the rest of the world, or who can repay whom.

> [!question] Entry Prediction  
> A country uses the US dollar as its own money. Oil is its major export. The oil price halves, and at the same time the dollar strengthens against other currencies.
>
> 1. Which of these can it use: devaluing its currency, setting its own interest rate, printing money, taxing imports, cutting government spending?
> 2. What do you miss if you analyze the two shocks separately and then add the results?

> [!check]- Answer & Why
>
> 1. It can tax imports (subject to trade rules) and cut spending. It cannot devalue (officially lower its currency's value), set an independent policy rate in the usual way, or print dollars. It has no currency of its own.
> 2. You miss that the second shock removes a cushion against the first. **[Inference]** An oil exporter with a floating currency (one whose price is set by the market) would usually see that currency fall when oil falls, which helps its other exports. Here the country's money *rose* instead.
>
> The naive step that fails is "external gap, so let the currency fall." There is no currency to let fall.

---

### Conceptual Why + Worked Example

#### Why one toolkit is enough

The four kinds of case look different, but they enter the same system through different doors.

| The case arrives as | It first moves | Then always check |
| --- | --- | --- |
| Rate decision | The cost of borrowing | Credit, asset prices, expectations, exchange rate, debt payments |
| Inflation shock | Prices | Jobs, expectations, wages, the import bill |
| Currency crisis | Exchange rate or reserves | Balance sheets, banks, inflation, debt |
| Tariff dispute | The price of imports | Inflation, input costs, exporters, saving versus investment |

Every response works by changing how much people spend, what they spend it on, or how that spending is financed. Each change lands on somebody, so a correct diagnosis never makes the cure free.

#### The episode: Ecuador, 2015 to 2017

- Ecuador has used the US dollar since 2000. Its average oil price was $93.23 from January to September 2014 and $45.37 by December, about 51% lower. [publications.iadb.org](https://publications.iadb.org/publications/english/document/The-Contractionary-Effects-of-Protectionist-Trade-Policy-in-a-Dollarized-Economy.pdf)
- In March 2015 it added temporary extra import taxes, called **surcharges**, of 5% to 45% on nearly 3,000 product categories, 38% of the total. [wto](https://www.wto.org/english/news_e/news17_e/bop_24jul17_e.htm)
- It told the World Trade Organization (WTO) that the aim was to protect its balance of payments against lower oil prices and a stronger dollar. [2009-2017.state.gov](https://2009-2017.state.gov/e/eb/rls/othr/ics/2016/wha/254527.htm)
- After an April 2016 earthquake it extended the measure, and removed it fully by June 2017. [publications.iadb.org](https://publications.iadb.org/publications/english/document/The-Contractionary-Effects-of-Protectionist-Trade-Policy-in-a-Dollarized-Economy.pdf)

#### Step 1: Classify

The oil collapse is a fall in the **terms of trade** (export prices relative to import prices). It cuts export earnings and government revenue. The dollar's rise is a second external shock: imports become cheaper for Ecuadorians and Ecuador's other exports become dearer to foreigners.

*Why this step:* "Oil and the dollar" is a headline. A classification says which flows of money change.

#### Step 2: Trace each shock

- **Oil:** fewer dollars arrive, the external gap widens, government revenue falls, spending is cut or borrowed for, and output and jobs come under pressure.
- **Strong dollar:** imports rise and non-oil exports weaken, so the external gap widens again and local producers lose sales.

*Why this step:* each arrow is a mechanism you can test. "The economy gets worse" is not.

#### Step 3: Cross the chains

Both chains widen the external gap, so they **reinforce** each other. Dollarization also means the usual shock absorber is missing, and the strong dollar moves relative prices the wrong way.

Money matters too. Banks create deposits when they lend, even in dollars. But Ecuador's central bank cannot create new dollar reserves. **[Inference]** A lasting outflow of dollars therefore tightens what banks can safely lend.

*Why this step:* adding two separate analyses would hide the missing absorber.

```mermaid
flowchart TD
    A["Oil price collapses"] --> B["Fewer export dollars"]
    A --> C["Less government revenue"]
    D["US dollar strengthens"] --> E["Imports cheaper, other exports dearer"]
    B --> F["External gap widens"]
    E --> F
    G["No national currency to fall"] -. "removes the cushion" .-> F
    C --> H["Spending under pressure"]
    H --> I["Output and jobs fall"]
    F --> J{"Which tools remain?"}
    J --> K["Surcharge: switch spending"]
    J --> L["Cuts: reduce spending"]
    J --> M["Borrow: postpone adjustment"]
```

#### Step 4: Constrain

The binding constraint is **paying for imports and public spending without a currency of its own**. Devaluation and money printing are out. Borrowing is limited by what lenders will supply.

The trade deficit is not automatically an economic loss. It becomes urgent here because the money that paid for it is drying up.

#### Step 5: Grade the mix

| Tool | External gap | Output and jobs | Government budget | Who pays |
| --- | --- | --- | --- | --- |
| Import surcharge (switches spending) | Narrows | Mixed: may favor local goods, but raises input costs | Gains revenue | Import buyers, firms using imported inputs |
| Spending cuts (reduce spending) | Narrows, as incomes and imports fall | Falls | Improves, by less than the cut | Public workers, service users, suppliers |
| Borrowing abroad | Financed, not narrowed | Cushioned for now | More debt | Future taxpayers |
| Internal devaluation (pushing local wages and prices down) | Narrows slowly | Painful while it happens | Debts feel heavier | Workers and debtors |

*Why this step:* no row helps every goal at no cost.

#### Step 6: Decide

**[Inference] One defensible verdict:** a temporary surcharge, combined with borrowing as a bridge and gradual spending adjustment, makes sense because the exchange rate is unavailable. Its price is high.

- A 2024 Inter-American Development Bank working paper found that the surcharges cut imports, while more exposed importing firms had weaker sales and employment growth. It found no measurable gain for local firms competing with imports. These are comparisons between firms, not a total for the whole economy. [publications.iadb.org](https://publications.iadb.org/publications/english/document/The-Contractionary-Effects-of-Protectionist-Trade-Policy-in-a-Dollarized-Economy.pdf)
- Ecuador told the WTO that the measure let it record a goods trade surplus. A surplus alone does not prove that, because imports also fall when incomes fall. [wto](https://www.wto.org/english/news_e/news16_e/bop_29nov16_e.htm)
- Legality was contested, and WTO members were divided on whether it complied. [wto](https://www.wto.org/english/news_e/news17_e/bop_24jul17_e.htm)

**What would change the verdict?** A brief oil dip would favor borrowing alone. A lasting one means a temporary tax only buys time, and spending or costs must still adjust.

---

### Faded Example: Egypt, March 2024

#### The dossier

- The official rate had been held at 30.85 pounds per dollar for about a year, while the black-market rate had reached as low as 71 pounds per dollar. [investing](https://investing.com/news/economy/egypts-central-bank-raises-interest-rates-by-200-bps-statement-3290383)
- Inflation had hit a record 38% in September 2023. [investing](https://investing.com/news/economy-news/egypt-central-bank-seen-holding-interest-rates-steady-reuters-poll-3596944)
- On 6 March 2024 the central bank raised its key rate by 6 percentage points to 27.75% and floated the pound, and an IMF loan program grew from $3 billion to $8 billion. [ksat](https://www.ksat.com/business/2024/03/06/egypt-floats-its-currency-and-agrees-with-the-imf-to-increase-a-bailout-loan-to-8-billion/)
- Shortly before, Egypt had announced a UAE investment deal expected to deliver $35 billion. [Al Jazeera](https://www.aljazeera.com/amp/news/2024/3/6/egypt-strikes-expanded-8-billion-deal-with-the-imf)
- The pound closed that day at 49.4 per dollar. [swissinfo](https://www.swissinfo.ch/eng/egypt-secures-imf-deal-after-pound-plunge,-bumper-rate-hike/73405180)

#### Steps completed for you

**1. Classify:** a foreign-currency shortage with a peg under strain, plus high inflation. The response combines an exchange-rate change, monetary tightening and outside money.

**2. Trace:** the shortage leads to delayed imports and a black market, which raise costs and limit output. The float raises the official price of dollars, which affects import prices, exporters and foreign-currency debts. The rate rise slows credit, may attract foreign funds and raises borrowers' interest bills.

**4. Constrain:** there were too few dollars to keep supplying them at 30.85.

> [!question] Fill steps 3, 5 and 6  
> **A.** By what percentage did the pound lose dollar value, from 30.85 to 49.4? Why might import prices *not* jump by the full official change?
>
> **B (step 3).** Name two interactions: one involving government debt, and one between the float and the incoming money.
>
> **C (step 5).** Fill the blanks.
>
| Tool | Helps | Hurts | Who pays |
| --- | --- | --- | --- |
| Float | Ends rationing at a false price | ____ | ____ |
| Rate rise | ____ | ____ | Borrowers, job seekers, government budget |
| IMF and UAE money | ____ | ____ | ____ |
>
> **D (step 6).** Give a verdict, its main cost, and one piece of evidence that would reverse it.

> [!check]- Answer & Why  
> **A.** $1 - 30.85/49.4 \approx 37.6\%$. A dollar now costs about 60% more pounds at the official rate, since $49.4/30.85 \approx 1.60$. These are different percentages because their bases differ. **[Inference]** Some importers were already paying black-market prices, and 49.4 is stronger than 71. Pass-through (how much of the currency change reaches prices) could be well below what the official jump suggests.
>
> **B.** A higher rate fights inflation but raises the government's interest bill, which worsens the budget and can raise debt. A float alone, with no dollars available, risks a further plunge. With large inflows, buyers can get dollars and the new rate has a better chance of holding. The money changes how the float works.
>
> **C.**
>
| Tool | Helps | Hurts | Who pays |
| --- | --- | --- | --- |
| Float | Ends rationing at a false price | Dearer imports and foreign-currency debt | Import buyers, dollar debtors |
| Rate rise | Restrains demand and expectations | Credit, output, interest bill | Borrowers, job seekers, government budget |
| IMF and UAE money | Rebuilds dollar supply and confidence | Adds loan obligations and conditions; investment gives investors claims on assets | Future taxpayers; the public, through conditions and assets given up |
>
> **D.** **[Inference]** The combination is defensible because each part covers a weakness in another. The cost is painful: high borrowing costs and a squeeze on real incomes. Persistent shortages and a new black market despite the inflows would reverse the verdict.
>
> Afterwards, inflation was down to 27.5% by June 2024, and the pound had strengthened to about 48.6 by early September. This fits the verdict but does not prove that the package alone caused either change. [investing](https://investing.com/news/economy-news/egypt-central-bank-seen-holding-interest-rates-steady-reuters-poll-3596944)

---

### Boundary Conditions & Failure Modes

#### Where the procedure can break

- **Directions without sizes.** If one force raises output and another lowers it, the net effect is unknown until you have magnitudes. Say what number would settle it.
- **Temporary or lasting.** A central bank may look through a brief price jump. The same response to a lasting one can let expectations drift.
- **Timing.** A tool can help later and hurt now. State both horizons.
- **Weak data.** Official rates, black-market rates and first estimates may tell different stories.
- **Law and enforcement.** Measures to protect the balance of payments should be temporary, preferably work through prices, and apply to imports generally. A legal rule may still be hard to enforce: the WTO's appeals court remained non-functioning as of September 2026. [wto](https://www.wto.org/English/tratop_E/bop_e/bop_info_e.htm)[businessmirror](https://businessmirror.com.ph/2026/09/16/wto-appellate-body-in-limbo-as-trade-wars-continue/)
- **Verdict is not forecast.** A sound decision can be followed by a bad outcome after a new shock.

#### Five claims to reject

| Claim | Why it fails |
| --- | --- |
| "Banks just lend out deposits." | Banks do not simply pass savers' deposits on to borrowers; lending creates deposits. Capital rules, borrower demand and the policy rate still limit it. |
| "A trade deficit is money lost." | The country receives goods and services, paid for by borrowing or selling assets. The risk depends on use, currency and whether the financing can stop. |
| "Government debt works like household debt." | A government can tax and roll over debt, and may issue its own money. Foreign-currency debt or a currency union weakens those powers, as Greece and Japan showed. |
| "Each episode needs its own toolkit." | All four move spending, relative prices and balance sheets. |
| "A correct diagnosis gives a free cure." | Every tool has a cost, a delay or a loser. [bankofengland](https://www.bankofengland.co.uk/quarterly-bulletin/2014/q1/money-creation-in%20the-modern-economy.) |

---

### Exit Check (Unassisted Problem & Transfer)

The countries and numbers below are **invented for practice**. Close the sections above. Write all six steps for each dossier before opening its answer.

#### Rubric

Score each dossier out of 12. My suggested passing mark is 9, with no zeros.

| Criterion | 0 points | 1 point | 2 points |
| --- | --- | --- | --- |
| Classify | Repeats the headline | Names some shocks | Names all, and whether temporary or lasting |
| Trace | Conclusions only | Partial chains | Mechanisms to prices, jobs, external payments and balance sheets |
| Interact | Treats shocks separately | Says they are linked | Shows what adds, offsets or changes a channel |
| Constrain | No limits named | Lists limits | Identifies which one binds and why |
| Grade the mix | One tool praised | Costs mentioned | Tool by goal, with who pays |
| Decide | No choice | Choice with a cost | Choice, cost and evidence that would reverse it |

#### Dossier A: The rate decision

> [!question] Veldara  
> Veldara has a floating currency and a 3% inflation target.
>
> - Inflation is 7.0%, up from 3.2%. **Core inflation** (excluding food and energy) is 4.2%, up from 3.1%.
> - A drought raised food prices 15%. Food is 30% of the price index. Energy prices are flat.
> - Expected inflation for next year rose from 3.0% to 4.5%.
> - Output is 1% below potential. The estimated neutral real rate is 1.5%.
> - The central bank raises its rate from 5% to 6.5%.
> - Most mortgages have rates that move with the policy rate. Government debt is 90% of GDP, half due within two years.
> - The government announces new spending worth 2% of GDP.
> - A minister says: "Banks have plenty of deposits to lend, so the rate rise will change nothing."
>
> **Evaluate the decision and the whole policy mix.**

> [!check]- Answer & Why  
> **Classify.** A drought supply shock (probably temporary), a government demand boost, and early signs of second-round effects (the first price rise feeding into others). Food supplies $0.30 \times 15 = 4.5$ of the 7.0 points.
>
> **Trace.** The rate rise works through loan costs, credit, asset prices, expectations and the currency. The real rate (rate minus expected inflation) goes from $5 - 4.5 = 0.5\%$ to $6.5 - 4.5 = 2.0\%$, moving from below neutral to above it.
>
> **Interact.** Drought and spending both push prices up. Spending and the rate rise pull demand in opposite directions. If the spending multiplier were 1 (an assumption), the spending alone would take output from 1% below potential to about 1% above. Flexible mortgages speed the squeeze on households. If the full 1.5 points reaches the debt coming due, the annual interest bill eventually rises by about $45\% \times 0.015 \approx 0.7\%$ of GDP.
>
> **Constrain.** A rate rise cannot grow food. The pressing limit is keeping expectations anchored, and they are already drifting.
>
> **Grade.** The rise restrains second-round inflation but costs jobs, strains borrowers and may strengthen the currency at exporters' expense. Broad spending cushions demand but works against the rise and adds debt.
>
> **Decide. [Inference]** Raise the rate, justified by rising core inflation and expectations, not by the drought alone. Replace broad spending with smaller, targeted food support. Cost: weaker demand and higher mortgage payments. Reverse course if core inflation and expectations fall back quickly or unemployment jumps.
>
> **The minister is wrong.** Lending is not limited to handing out existing deposits. A higher rate changes the price of new and flexible-rate loans and the number of borrowers who can afford them.

#### Dossier B: The inflation shock

> [!question] Korriba  
> Korriba imports all its oil and has a floating currency.
>
> - Oil imports equal 4% of GDP. The current account deficit (the broad external gap) is 2% of GDP.
> - The world oil price doubles.
> - Expectations had stayed at 3%. Unions now ask for 10% raises.
> - The government proposes freezing pump prices with a **subsidy** (a payment that holds a price down) costing 3% of GDP. The central bank would finance it by buying government bonds.
>
> Calculate the current account deficit if oil quantity is unchanged. Recalculate if higher pump prices would cut quantity by 10%. Hold everything else fixed. **Then evaluate the proposal.**

> [!check]- Answer & Why  
> **Calculate.** With unchanged quantity, the oil bill is 8% of GDP and the deficit is $2 + 4 = 6\%$. With 10% less oil, the bill is $4 \times 2 \times 0.9 = 7.2\%$ and the deficit is 5.2%.
>
> **Classify.** A cost-push and terms-of-trade shock. The country as a whole has become poorer. Policy can redistribute that loss or delay it, not remove it.
>
> **Trace.** Higher costs raise prices and lower output, the stagflation pattern of 1973 and 1979. A larger import bill puts downward pressure on the currency.
>
> **Interact.** A weaker currency raises the local oil price again. A freeze removes the reason to use less oil, keeping the dollar bill high, while its subsidy cost grows if the currency falls. Money-financed spending supports demand and can weaken both the currency and expectations.
>
> **Constrain.** Expectations and external financing are both under strain.
>
> **Grade.** The freeze lowers measured inflation now and protects drivers, including rich ones. It costs the budget and risks more inflation later. Passing prices through saves oil but hits poor households at once.
>
> **Decide. [Inference]** Reject the money-financed freeze. Pass prices through, send targeted cash to poorer households, pay for it through taxes or ordinary borrowing, and tighten enough to stop a wage-price spiral. Cost: an immediate price jump, lower real incomes and some lost jobs. A shock that clearly lasts only weeks could justify brief price smoothing financed without money creation.

#### Dossier C: The currency crisis

> [!question] Marisal  
> Marisal pegs at 20 pesos per dollar.
>
> - Reserves are $12 billion, falling by $2 billion a month. Imports are $4 billion a month.
> - Foreign-currency debt due within a year is $15 billion.
> - Firms owe $30 billion and earn mostly pesos.
> - Government debt is 70% of GDP, half in dollars. Banks hold many government bonds.
> - Markets expect 28 pesos per dollar if the peg breaks.
> - Options: raise the policy rate from 8% to 25%, float, limit money leaving (**capital controls**), or borrow $15 billion from the IMF with conditions.
> - A politician says: "A government is like a family. Cut spending until the debt is paid."
>
> **Evaluate, with calculations.**

> [!check]- Answer & Why  
> **Calculate.** Reserves cover $12/4 = 3$ months of imports and $12/15 = 0.8$ of debt due. At this pace they run out in 6 months, likely with a crisis sooner. At 28, a dollar costs 40% more pesos. Firms' debt rises from 600 billion to 840 billion pesos. Government debt rises from 70% to $35 + 35 \times 1.4 = 84\%$ of GDP, holding peso GDP fixed.
>
> **Classify.** Capital flight and an attack on a peg, with foreign-currency balance-sheet risk.
>
> **Trace and interact.** A fall in the peso helps export prices but the dollar debts can turn it into a spending collapse. A steep rate rise may keep money at home, but it slows output and lowers bond prices, damaging banks. Fear that others will leave can make refinancing fail.
>
> **Constrain.** Reserves bind first. With free capital movement, a peg also ties interest rates to the job of defending it.
>
> **Grade.** Defending buys time but spends reserves and squeezes borrowers. Floating saves reserves but raises debt burdens and inflation. Controls slow flight but can deter future investment. IMF money raises reserves plus the loan to $27 billion if all of it were available at once (loans usually arrive in instalments), with conditions and repayment.
>
> **Decide. [Inference]** Arrange IMF financing, move to a managed float, use temporary controls, and set rates to limit inflation without crushing banks. Stand ready to lend pesos to solvent banks. Restructure debt if it cannot be repaid on realistic assumptions. Costs fall on dollar borrowers, import buyers, taxpayers and investors facing restrictions. Much larger reserves and small dollar debts would strengthen the case for a defense.
>
> **The family claim fails.** A government can tax, roll over debt and issue pesos, and its cuts reduce other people's incomes. Sharp cuts can shrink GDP and worsen the debt ratio. It still cannot print dollars, so the constraint is real.

#### Dossier D: The tariff dispute

> [!question] Halden versus Ostra  
> Halden has a floating currency, ample reserves and 2% inflation, its target. Output is at potential.
>
> - Its current account deficit is 4% of GDP, and its budget deficit has widened from 3% to 6%.
> - It imposes a 20% tariff on all goods from Ostra only, citing a $60 billion **bilateral** (two-country) deficit.
> - It invokes the balance-of-payments exception.
> - Ostra's goods are 5% of the consumer basket. Assume 90% of the tariff reaches buyers. Some Halden factories use Ostra's parts.
> - Ostra threatens tariffs on Halden's farm exports and files a WTO complaint.
>
> **Evaluate.**

> [!check]- Answer & Why  
> **Calculate.** The direct rise in the price level is about $5\% \times 20\% \times 90\% = 0.9$ percentage points.
>
> **Classify.** A trade-policy shock that raises costs, on top of a government demand boost.
>
> **Trace.** Buyers switch partly to local or third-country goods (**trade diversion**). Factories pay more for parts. The currency may strengthen, offsetting some of the tariff and hurting exporters. Retaliation hits farms.
>
> **Interact.** At potential output, extra government demand leaves little room to replace imports and can widen the saving-investment gap. If price pressure leads the central bank to raise rates, a stronger currency can widen the external gap further. The tariff can cut the Ostra deficit while the overall deficit barely moves.
>
> **Constrain.** **[Inference]** The exception looks weak: there is no reserve shortage, and the measure targets one country rather than imports generally. It also conflicts with **most-favored-nation** treatment, the rule against singling out a member. A panel win for Ostra might still be stalled by appeal if the two have not agreed to another appeal route.
>
> **Grade.** Protected producers may gain. Consumers, parts users, exporters and farmers lose. Revenue offsets only part of the budget gap.
>
> **Decide. [Inference]** Reject the tariff as a fix for the overall deficit. Narrow the budget gap gradually, and help displaced workers directly. Cost: some households pay more tax or receive less. A genuine reserve emergency and a broad temporary surcharge would make the exception claim stronger.

#### Transfer: none of the four doors

> [!question] A novel case  
> Money sent home by workers abroad equals 9% of a country's GDP. It suddenly falls by one third. The currency floats, and the current account deficit was 1% of GDP. Run the six steps briefly.

> [!check]- Answer & Why  
> The loss is 3% of GDP, so with all else unchanged the deficit becomes 4%. **Classify** it as a loss of outside income and foreign currency. **Trace** it to lower household spending and pressure on the currency. **Interact:** depreciation raises the peso value of the money still sent home, but also raises import prices while demand is weak. **Constrain** by checking reserves and foreign-currency debt. **Grade:** rate rises support the currency but deepen the slump; targeted support helps households but adds debt. **Decide [Inference]:** let the currency absorb part of the shock, support the hardest-hit, and raise rates if inflation expectations drift. Use reserves to smooth disorderly moves, especially if the fall is temporary.

---

### Retention Anchors

**The six moves:** Classify, Trace, Cross, Constrain, Grade, Decide.

**Decision triggers**

- Two shocks: ask whether one changes how the other works.
- Foreign-currency debt: recheck the effects of depreciation.
- A peg or shared currency: check which tools are actually left.
- Several policies: put each tool against each goal.

**Invariants**

- A loan creates a deposit, and repayment destroys money.
- An external deficit must be financed.
- Borrowing moves a cost through time.
- Every verdict needs a payer and a condition that would reverse it.

**Error traps**

- Judging a tariff by one bilateral balance.
- Treating a price freeze as removal of a cost.
- Using the household analogy, or assuming governments face no limit.
- Claiming that a policy caused an outcome only because the outcome followed it.

## Chapter 8 Synthesis: Sovereign Debt, IMF Rescues, and Transfer

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["First disturbance: cost, spending, policy or confidence shock"] --> B["Yields rise or currency falls"]
    B --> C["Rollover gets dearer as debt reprices"]
    B -->|"debt in foreign currency"| D["Debt burden: currency owed, r, g, primary balance"]
    C --> D
    D -->|"weaker outlook"| E["Risk premium rises"]
    E --> B

    B -->|"higher yields"| F["Existing bond prices fall"]
    F --> G["Margin calls and forced sales"]
    G --> F
    F --> H["Banks holding bonds lose capital"]
    H --> I["Less credit or a bailout"]
    I --> D

    C --> J{"Credible backstop in the currency owed?"}
    J -->|"yes"| K["Panic can stop, debt arithmetic remains"]
    J -->|"no"| L["Financing gap"]

    L --> M["New financing, such as IMF tranches with conditions"]
    L --> N["Adjustment: taxes, spending, exchange rate"]
    L --> O["Debt relief: new terms, with creditor losses"]
    N -->|"less borrowing"| D
    N -->|"possibly lower output"| D
    O --> D

    K --> P["Verdict: who pays, confidence, what would reverse it"]
    M --> P
    N --> P
    O --> P
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode if you mix them up |
| --- | --- | --- | --- |
| **A:** Cash shortage (liquidity) vs **B:** Unsustainable debt (solvency) | The government could repay over time but cannot roll over today | The needed taxes and cuts are not realistic even with calm markets | Lending more to an insolvent borrower postpones the loss |
| **A:** Own-currency debt vs **B:** Foreign or shared-currency debt | The government's central bank can create the money owed | The government cannot create it on its own decision | Assuming every government has the same escape routes |
| **A:** Primary balance vs **B:** Overall balance | You are testing the debt ratio with the debt dynamics formula | You want total new borrowing, including interest | Counting interest twice, or leaving it out |
| **A:** Debt in money terms vs **B:** Debt-to-GDP ratio | You need the size of a payment or a financing gap | You are judging the burden against the economy's size | Calling a record money figure a crisis by itself |
| **A:** Central-bank backstop vs **B:** IMF program | The problem is panic in debt the central bank can buy in its own currency | Foreign currency is missing and outside lenders are needed | Expecting local money creation to pay foreign-currency bills |
| **A:** Postponing payments vs **B:** Cutting face value | The main problem is the timing of cash payments | The total burden itself is too heavy | Reporting breathing space as if debt had been cancelled |
| **A:** Financing vs **B:** Adjustment | You need to cover payments now | You need to change the future gap | Treating a loan as a cure, or expecting instant adjustment |

### Interleaved Practice Set

> [!question] Problem 1: The calm minister  
> Lumera borrows in its own currency. Debt is 80% of GDP, nominal growth is 3%, and the primary surplus is 1% of GDP. The average interest rate on the debt was 4%. New borrowing now costs 8%, and one quarter of the debt reprices this year.
>
> The minister says, "We run a surplus and print our own money, so nothing changes."
>
> 1. Find next year's debt ratio.
> 2. Find the ratio one year ahead if the **whole** debt carried 8%, with everything else unchanged.
> 3. Judge the minister's claim.

> [!check]- Answer & Why  
> **1. A quarter reprices**
>
> The average rate is $0.75 \times 4\% + 0.25 \times 8\% = 5\%$.
>
> $$
> d_{next} = 0.80 \times \frac{1.05}{1.03} - 0.01 \approx 80.6\%
> $$
>
> **2. All of it at 8%**
>
> $$
> d_{next} = 0.80 \times \frac{1.08}{1.03} - 0.01 \approx 82.9\%
> $$
>
> The primary surplus needed to hold the ratio steady would be $0.80 \times 0.05 / 1.03 \approx 3.9\%$ of GDP.
>
> **3. The claim fails**
>
> - A surplus of 1% is not enough to stop the ratio rising, even this year (the threshold is about 1.6%).
> - The pressure grows as more debt reprices, if the rate stays high.
> - Own-currency borrowing lowers the risk of running out of cash. It leaves inflation, exchange-rate and interest-cost limits in place.
>
> **What would reverse the judgment:** faster nominal growth, lower borrowing rates or a larger primary surplus.

> [!question] Problem 2: The helpful depreciation  
> Corvia's public debt is 60% of GDP, half of it owed in foreign currency. Its currency falls so that each unit of foreign currency now costs 25% more in local money. An adviser says, "Exports will rise, so this improves our debt position."
>
> Hold GDP in local money unchanged for the first calculation. What is the new debt ratio, and what is missing from the advice?

> [!check]- Answer & Why  
> The local-currency part stays at 30% of GDP. The foreign-currency part becomes $30 \times 1.25 = 37.5\%$.
>
> The new ratio is **67.5%**.
>
> What the advice misses:
>
> - The debt burden jumps at once, while any export gain may take time.
> - Imports become dearer, which can raise inflation.
> - Higher foreign-currency payments may widen the financing gap.
>
> Exports and nominal GDP may later rise and offset some of the damage. The adviser needs to show how large that effect is and how soon it arrives.

> [!question] Problem 3: The sudden sell-off  
> Norvale announces large tax cuts with no funding plan while inflation is high. Its government bond yields jump. Pension funds that borrowed to hold those bonds receive margin calls and start selling. The central bank has been raising rates.
>
> Trace the loop, then say what the central bank and the government should each do.

> [!check]- Answer & Why  
> **First disturbance:** the unfunded announcement changes expected borrowing and inflation.
>
> **Loop:** yields up → bond prices down → margin calls → forced sales → bond prices down again.
>
> **Central bank:** buy bonds on a temporary and targeted basis to interrupt the forced selling. State clearly when and why the buying will end, because open-ended purchases could clash with the fight against inflation.
>
> **Government:** fund, delay or withdraw the tax cuts. Bond buying can stop a panic but does not repair the fiscal plan.
>
> **Who pays:** possibly pension funds that sold at low prices, borrowers facing higher rates, and taxpayers if the central bank loses money on its purchases.
>
> **What would reverse the diagnosis:** if yields had jumped by similar amounts in comparable countries at the same time, a global shock would be a stronger explanation than the announcement.

> [!question] Problem 4: Filling the gap  
> Belmara uses a shared currency and needs 20 billion this year that private lenders will not provide. The IMF offers 8 billion in tranches, partner governments offer 4 billion, and the budget plan saves 5 billion.
>
> 1. How much remains, and what could fill it?
> 2. Suppose that after a year, debt is 87 instead of 90, but GDP is 95 instead of 100 (same money units in each case). What happened to the debt ratio?

> [!check]- Answer & Why  
> **1. The remaining gap**
>
> $20 - 8 - 4 - 5 = 3$ billion.
>
> It needs more financing, more adjustment or debt relief. Postponing 3 billion of repayments would be one form of relief. It helps this year's cash flow without cutting the face value of debt.
>
> Belmara cannot decide on its own to create the shared currency. Tranches also depend on reviews, so the 8 billion may not all arrive if conditions are missed or the program changes.
>
> **2. The ratio**
>
> It moves from $90/100 = 90\%$ to $87/95 \approx 91.6\%$.
>
> Debt is lower than it would have been, yet the ratio is higher because GDP fell by proportionally more. This does not show that all adjustment fails. It shows that output effects must be counted.

### Novel Transfer Challenge

> [!question] The island with empty hotels  
> Tavira is a tourism-dependent island whose currency is pegged to the US dollar. A disease outbreak abroad stops most visitors.
>
> - Usable reserves are USD 2.0bn, and the government wants to keep at least USD 1.0bn.
> - Debt principal of USD 1.5bn falls due within a year.
> - The external deficit, including interest but excluding principal, will be USD 1.2bn.
> - No new private lending is expected.
> - Public debt is 100% of GDP, and 70% of that debt is in dollars.
> - Local banks hold much of the local-currency government debt.
>
> Available support is an IMF loan of USD 0.8bn, a friendly government's loan of USD 0.3bn, and import savings of USD 0.3bn from domestic adjustment.
>
> A minister proposes three things: print local currency to cover the gap, freeze fuel prices, and devalue by enough that each dollar costs 30% more.
>
> Using **Classify, Trace, Cross, Constrain, Grade, Decide**, assess the plan.

> [!check]- Answer & Why  
> **Classify**
>
> The first disturbance is a collapse in foreign-currency earnings. It creates an external financing problem that can become a debt and banking problem.
>
> **Trace**
>
> Visitors stop → dollar income falls → reserves drain → doubts about the peg and repayment grow → people move money out → reserves drain faster.
>
> **Cross**
>
> The gap is the payments due minus the reserves that can be spent:
>
> $$
> (1.5 + 1.2) - (2.0 - 1.0) = 1.7 \text{ billion dollars}
> $$
>
> Support and adjustment provide $0.8 + 0.3 + 0.3 = 1.4$ billion. That leaves **USD 0.3bn**, for example through postponed repayments, further financing or further adjustment. This assumes the loans arrive on time and no extra capital flight occurs.
>
> A 30% devaluation, holding local-currency GDP unchanged at first, moves debt from 100% to:
>
> $$
> 30 + 70 \times 1.3 = 121\% \text{ of GDP}
> $$
>
> **Constrain**
>
> - Printing local currency does not create dollars. Under a peg, people may exchange the new money for reserves.
> - A fuel price freeze does not remove the cost. Suppliers, the government or consumers facing shortages bear it.
> - Devaluation may help restore competitiveness, but it cannot bring tourists back while travel is stopped. It also raises import prices and the dollar debt burden.
> - Restructuring local debt can weaken the banks that hold it, leading to less credit or a bailout.
>
> **Grade**
>
> High confidence that printing money cannot close the dollar gap. Lower confidence on whether the debt is sustainable, because that depends on when tourism recovers and on interest rates, growth and the primary balance.
>
> **Decide**
>
> - Seek the official loans and ask creditors to postpone at least the remaining USD 0.3bn, preferably with a safety margin.
> - Replace a broad price freeze with targeted, funded help for poorer households.
> - Do not devalue as a quick fix. Review the peg if reserves keep falling faster than planned.
> - Check bank capital before changing the terms of local government debt.
>
> **Who pays:** households and firms through adjustment, creditors through delay, and future taxpayers through the new loans.
>
> **What would reverse the judgment:** a quick tourism recovery could make temporary financing enough. A long collapse could require deeper debt relief and make the peg impossible to defend.

