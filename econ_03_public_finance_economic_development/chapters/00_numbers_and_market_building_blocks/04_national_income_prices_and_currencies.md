## National Income, Prices, and Currencies

### Advance Organizer

A government says, "Our economy grew 20% this year, and our debt is under control." Before you can judge that, you need to know three things:

1. What "the economy" measures.
2. How much of the 20% is only higher prices.
3. Which currency the debt is owed in.

**A real case to hold on to.** From 1991, Argentina pegged its peso to the US dollar. A **peg** is an exchange rate that a government promises to hold fixed. Argentina's government debt was mainly owed in dollars. The country gave up the peg in January 2002, and within weeks one dollar cost more than 3 pesos instead of 1. What that does to a debt is something you will be able to work out yourself. [Learning from Argentina's Crisis +3](https://www.frbsf.org/economic-research/publications/economic-letter/2002/october/learning-from-argentina-crisis)

**Two refreshers.** A percentage change is measured against the starting value. Growth rates that act together multiply as growth factors, such as $1.10 \times 1.20$.

> [!question] Entry Prediction  
> In an invented country whose money is the **crown**, the only product is bread.
>
> - Last year the bread was worth 1,000 crowns, at 10 crowns a loaf.
> - This year it is worth 1,320 crowns, at 12 crowns a loaf.
>
> (a) By what percentage did the *number of loaves* grow?  
> (b) The government owes 2 billion US dollars. The price of one dollar moves from 50 to 75 crowns. It borrows nothing new. What happens to the debt counted in crowns?

> [!check]- Answer & Why  
> (a) **10%**, not 32%. Loaves went from $1000/10 = 100$ to $1320/12 = 110$. The rest of the money growth came from the higher price.
>
> (b) It rises from **100 billion to 150 billion crowns**. The government owes the same dollars, but each one now costs more crowns.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: What a country produces is also what it earns

A farmer grows wheat and sells it to a baker for 40 crowns. The baker turns it into bread and sells the bread to families for 100 crowns. Assume the farmer buys nothing from anyone else.

| Producer | Sales | Bought from others | Value added | Who receives the value added |
| --- | --- | --- | --- | --- |
| Farmer | 40 | 0 | 40 | workers 30, owner 10 |
| Baker | 100 | 40 | 60 | workers 35, owner 25 |
| **Total** | 140 | 40 | **100** | **100** |

**Value added** means what a producer sells minus what it bought from other producers.

Adding all sales gives 140, which counts the wheat twice: once as wheat and again inside the bread. Three routes give the correct figure:

- the **final** product, meaning the one not used up to make something else (bread, 100)
- the sum of value added ($40 + 60 = 100$)
- the sum of incomes ($30 + 10 + 35 + 25 = 100$)

**Gross domestic product (GDP)** is the value of all final goods and services produced inside a country during a period, usually a year. It measures total output and, seen from the other side, total income.

#### Step 2: Splitting money growth into prices and quantities

A **nominal** value is counted in the prices of its own time. A **real** value removes the effect of price changes. A general rise in prices is called **inflation**.

Return to the bread. The value is price times number of loaves, so it can be drawn as the area of a rectangle.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 340" width="100%" role="img" aria-label="Rectangle areas splitting money growth into a price part, a quantity part and an overlap">  
<title>Money growth as areas (svg_diagram)</title>  
<rect x="0" y="0" width="520" height="340" fill="`#ffffff`" />  
<text x="260" y="20" text-anchor="middle" font-size="14" fill="`#111111`">Money growth as areas (svg_diagram)</text>  
<rect x="70" y="80" width="360" height="200" fill="`#dbe4f0`" stroke="`#333333`" />  
<rect x="70" y="40" width="360" height="40" fill="`#f6c99f`" stroke="`#333333`" />  
<rect x="430" y="80" width="36" height="200" fill="`#bfe3c0`" stroke="`#333333`" />  
<rect x="430" y="40" width="36" height="40" fill="`#e3c8ee`" stroke="`#333333`" />  
<text x="250" y="185" text-anchor="middle" font-size="14" fill="`#111111`">last year: 100 × 10 = 1,000</text>  
<text x="250" y="65" text-anchor="middle" font-size="13" fill="`#111111`">higher price on old loaves: +200</text>  
<text x="448" y="185" text-anchor="middle" font-size="12" fill="`#111111`">+100</text>  
<text x="448" y="65" text-anchor="middle" font-size="12" fill="`#111111`">+20</text>  
<text x="60" y="84" text-anchor="end" font-size="12" fill="`#111111`">10</text>  
<text x="60" y="44" text-anchor="end" font-size="12" fill="`#111111`">12</text>  
<text x="430" y="296" text-anchor="middle" font-size="12" fill="`#111111`">100</text>  
<text x="468" y="296" text-anchor="middle" font-size="12" fill="`#111111`">110</text>  
<text x="260" y="322" text-anchor="middle" font-size="13" fill="`#111111`">number of loaves</text>  
<text x="24" y="170" text-anchor="middle" font-size="13" fill="`#111111`" transform="rotate(-90 24 170)">price per loaf (crowns)</text>  
</svg>

The extra 320 crowns has three pieces: 200 from price alone, 100 from quantity alone, and 20 from the higher price applying to the extra loaves. That last corner is why $32\% \neq 20\% + 10\%$.

#### Step 3: The rule, derived

Label price $P$ and quantity $Q$, with 0 for last year and 1 for this year. Divide this year's money value by last year's:

$$
\frac{P_1 Q_1}{P_0 Q_0} = \frac{P_1}{P_0} \times \frac{Q_1}{Q_0}
$$

Call money growth $n$, inflation $p$ and real growth $g$:

$$
1+n = (1+p)(1+g) \qquad\Rightarrow\qquad g = \frac{1+n}{1+p} - 1
$$

Check with the bread: $1.32 / 1.20 - 1 = 0.10$.

The shortcut $g \approx n - p$ works when both rates are small. It drifts when they are large: here it gives 12% instead of 10%.

#### Worked example: two products

With many products you cannot add loaves to haircuts. Instead, value **this year's quantities at last year's prices**. The result is **real GDP**.

|  | Last year: quantity × price | This year: quantity × price | This year at last year's prices |
| --- | --- | --- | --- |
| Bread | 100 × 10 = 1,000 | 110 × 12 = 1,320 | 110 × 10 = 1,100 |
| Haircuts | 20 × 50 = 1,000 | 18 × 60 = 1,080 | 18 × 50 = 900 |
| **GDP** | **2,000** | **2,400** (nominal) | **2,000** (real) |

1. Money growth is $2400/2000 - 1 = 20\%$. This mixes prices and quantities.
2. Real growth is $2000/2000 - 1 = 0\%$. Prices are held fixed, so only quantity changes can show up.
3. Inflation is $2400/2000 - 1 = 20\%$. This compares the *same* quantities at new and old prices.
4. The check is $1.20 \times 1.00 = 1.20$.

More bread and fewer haircuts added up to no overall growth.

> [!question] Faded example: your turn  
> Rice goes from 200 sacks at 5 crowns to 240 sacks at 6. Bus rides go from 100 at 10 crowns to 90 at 12. Nominal GDP goes from 2,000 to 2,520. Find real GDP this year, real growth and inflation.

> [!check]- Answer & Why
>
> - Real GDP is $240 \times 5 + 90 \times 10 = 2100$, using old prices so that price changes cannot count as growth.
> - Real growth is $2100/2000 - 1 = 5\%$.
> - Inflation is $2520/2100 - 1 = 20\%$.
> - The check is $1.05 \times 1.20 = 1.26$, which matches money growth of 26%.

#### Step 4: Exchange rates and foreign debt

An **exchange rate** is the price of one currency in another. Here it is quoted as *crowns per dollar*. If it rises from 50 to 75, the crown is **weaker**, because you need more crowns to buy the same dollar.

| Government owes | At 50 per dollar | At 75 per dollar |
| --- | --- | --- |
| $2 billion | 100 billion crowns | **150 billion crowns** |
| 100 billion crowns | 100 billion crowns | 100 billion crowns |
| Yearly interest of 5% on the $2 billion | 5 billion crowns | **7.5 billion crowns** |

The rule for a foreign-currency debt is:

$$
\text{debt in home money} = \text{exchange rate} \times \text{debt in foreign money}
$$

**Watch the percentages.** The dollar became 50% more expensive. The crown did *not* lose 50%. One crown used to buy $1/50 = 0.020$ dollars and now buys $1/75 \approx 0.0133$, a loss of 33.3%.

**Compare the debt with income.** Suppose GDP is 400 billion crowns and the dollar debt is the only debt.

| Situation | Debt ÷ GDP |
| --- | --- |
| Before | 100 / 400 = 25% |
| Crown weakens, nominal GDP unchanged | 150 / 400 = 37.5% |
| Crown weakens, nominal GDP rises 10% | 150 / 440 ≈ 34.1% |

This ratio compares two sizes. The debt is not a slice taken out of GDP.

> [!question] Faded example: your turn  
> A government owes $3 billion. The rate moves from 40 to 50 crowns per dollar. Find the crown debt before and after, its percentage change, and how much value the crown lost.

> [!check]- Answer & Why  
> The debt goes from 120 to 150 billion crowns, up **25%**, the same rise as the price of the dollar. The crown's value goes from $1/40 = 0.025$ to $1/50 = 0.020$ dollars, down **20%**. The two percentages differ because they start from different bases.

### First-Principles Mechanism & Misconceptions

**Why output equals income.** Each crown a buyer pays is received by someone: a worker, an owner, a lender, a landlord, or the government if part of the price is a tax. When every receiver is counted once, the two totals match.

**Why a weak currency bites.** A government mostly collects taxes in its own money. A dollar debt has to be paid in dollars, so it must buy them at whatever the rate is now.

```mermaid
flowchart TD
    A["Crown weakens"] --> B["Each dollar costs more crowns"]
    B --> C["Dollar debt and interest grow in crowns"]
    B --> D["Imports, goods bought from abroad, tend to cost more"]
    D --> E["Inflation tends to rise"]
    E --> F["Nominal GDP can rise with no extra output"]
    C --> G["Debt compared with GDP"]
    F --> G
```

**Where the simple model stops:**

- A government or country that reliably earns dollars, for example by selling exports (goods sold abroad), is better protected.
- GDP leaves out unpaid work such as caring for your own children.
- New products and changes in quality make inflation hard to measure. Statistics offices also update the comparison prices often, instead of keeping one old year's prices for long.

> [!question] Predict: misconception 1  
> "GDP is 400 billion crowns, so the government has plenty of money to cover a 150 billion debt." True or false?

> [!check]- Answer & Why  
> **False.** *Refute:* GDP is the income of everyone producing in the country, mostly families and businesses. It is not a government bank account. *Repair:* if the government collects 15% of GDP in taxes, it receives 60 billion a year, and that must also pay for schools, roads and salaries. The debt is 2.5 times its yearly tax money. GDP tells you the size of the pool that taxes come from, not what the government holds.

> [!question] Predict: misconception 2  
> "Money GDP rose 20%, so people have 20% more goods and services." What would you need to check?

> [!check]- Answer & Why  
> **Check inflation.** *Refute:* in the bread and haircuts example, money GDP rose 20% and real GDP did not rise at all. *Repair:* divide the money growth factor by the price growth factor before saying anything about quantities.

### Contrasting Cases

| Case | Nominal change | Price change | What really happened |
| --- | --- | --- | --- |
| A. Big headline | +50% | +50% | $1.50/1.50 - 1 = 0\%$: no real growth |
| B. Dull headline | +2% | −3% (prices fell) | $1.02/0.97 - 1 \approx 5.2\%$: strong real growth |
| C. **Non-example:** an old house is resold | money changes hands | not relevant | The house is not new output. Only new services, such as the agent's work, count. |

For debt, compare two governments facing the same fall in their currency. One that owes dollars sees the debt jump when counted in home money. One that owes its own currency sees **no direct jump**, although it can still face other trouble, such as higher interest on new borrowing.

**Back to Argentina.** Government debt compared with GDP was close to 65% in 2001 and an estimated 119% by June 2002. For 2002, the IMF (International Monetary Fund, an international lender to governments) estimated that real GDP fell 11%, while consumer prices rose about 42% by year's end. [frbsf](https://www.frbsf.org/economic-research/publications/economic-letter/2002/october/learning-from-argentina-crisis)[imf](https://www.imf.org/en/news/articles/2015/09/28/04/53/pn0388)

Read this carefully. The two debt ratios come from different reports and may not be measured identically. The weaker peso was a major force, but falling output and other borrowing can also move the ratio, so do not assign the whole jump to the exchange rate.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain (i) why adding up all sales overstates GDP and (ii) why real growth is not exactly money growth minus inflation.

> [!check]- Answer & Why  
> (i) Goods used to make other goods are counted again inside the final product. Counting only final goods, or only value added, removes the repeat.
>
> (ii) Money value is price times quantity, so the growth factors **multiply**. Subtraction ignores the overlap, where higher prices apply to the extra quantity.

> [!question] 2. Discrimination  
> Which of these raises this year's real GDP?  
> (a) All prices double and quantities stay the same.  
> (b) Bakeries bake and sell more bread.  
> (c) A neighbour sells you a used bicycle.  
> (d) The government borrows dollars from abroad.

> [!check]- Answer & Why  
> **Only (b).** It is more current production. (a) changes only nominal value. (c) moves an item produced earlier. (d) moves money and creates a debt, but the loan itself produces nothing.

> [!question] 3. Novel transfer  
> A government in another country, whose money is the mark, owes $4 billion plus 90 billion marks. The rate moves from 20 to 30 marks per dollar. Nominal GDP moves from 500 to 600 billion marks, and inflation is 25%. It borrows nothing new.  
> Find the debt before and after, debt ÷ GDP before and after, and real growth. An official says, "The ratio barely moved, so all is well." Judge that claim.

> [!check]- Answer & Why
>
> - Debt before: $4 \times 20 + 90 = 170$ billion marks.
> - Debt after: $4 \times 30 + 90 = 210$ billion marks, up about 23.5%. Only the dollar part was revalued.
> - Ratio: $170/500 = 34\%$ before and $210/600 = 35\%$ after.
> - Real growth: $1.20/1.25 - 1 = -4\%$.
>
> **The claim is too comfortable.** The economy produced less. Higher prices enlarged nominal GDP and offset most of the debt increase in the ratio. A steady ratio does not show that output is healthy or that the dollar risk has gone.

> [!question] 4. Spiral link: growth, interest and later money  
> You lend 100 crowns for one year at 8% interest. Prices rise 10%. Are you able to buy more or less than before, and by what percentage?

> [!check]- Answer & Why  
> **About 1.8% less.** You get 108 crowns back, but the growth factor of what you can buy is $1.08/1.10 \approx 0.982$. An interest rate is nominal too, so inflation has to be divided out. When you judge the value of later money, ask what it will buy, not only how many crowns arrive.

### Retention Anchors

**Primitives**

- GDP: the value of final output produced in a country in a period, equal to the income it generates.
- Nominal uses the prices of the time. Real holds prices fixed.
- Exchange rate: the price of one currency in another. Always check which way it is quoted.

**Causal edges**

- Money growth factor = price factor × real growth factor.
- Weaker home currency → foreign debt and its interest cost more home money.
- Higher prices → nominal GDP can rise, which can soften or hide a rise in debt compared with GDP.

**Refuted**

- ✗ "GDP is the government's money." It is the whole country's production and income.
- ✗ "A bigger money figure means more goods." Divide out inflation first.
- ✗ "No new borrowing means the debt cannot grow." A foreign-currency debt can grow in home money through the exchange rate alone.
