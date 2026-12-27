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
