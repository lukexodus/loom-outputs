## What a Spread Pays For

### Advance Organizer

**Where you are:** Chapter 5 of 9, unit 30 of 56. You can already work out what a default costs on average. Now you will ask whether a bond **pays you enough** for it.

**The problem:** Two bonds promise $100 in one year. One is cheaper, so it offers a higher rate. What is that extra rate paying for?

| You need this first | Refresher | Why it comes first |
| --- | --- | --- |
| Default Arithmetic | Expected loss = amount exposed × probability of default (PD) × loss given default (LGD, the share lost if default happens). | It prices the damage. |
| Yield | The yield is the one rate that turns a bond's promised payments into its price. | It turns two prices into two comparable rates. |
| Small-change shortcut | When $x$ is small, $\frac{1}{1-x} \approx 1 + x$. | It gives the quick rule at the end. |

**Your path:** credit spread → breakeven spread → risk and liquidity premiums.

All firms, banks and example numbers here are invented for teaching. Research findings carry citations.

> [!question] Entry Prediction  
> A one-year government bond, which we treat as unable to default, yields 4%. A one-year bond from Harbor Co. yields 7%. You estimate Harbor's PD at 2%. If it defaults, you recover 40 cents of each dollar owed.
>
> 1. Is 7% too little, just enough, or more than enough to match the government bond on average?
> 2. Does the 3-point gap mean "a 3% chance of default"?
>
> Write down both answers and one reason for each.

> [!check]- Answer & Why
>
> 1. **More than enough**, on your estimates. About 5.26% would be enough.
> 2. **No.** The gap mixes together how often default happens, how much is lost, and extra pay for bearing the risk. One number cannot be read as a probability.
>
> You will build both answers below.

### Concrete-to-Abstract Model

#### Step 1: Two prices become one gap

Each bond promises $100 in one year and nothing before then.

| Bond | Price today | Yield hidden in the price |
| --- | --- | --- |
| Government | $96.15 | $100 / 96.15 - 1 \approx 4\%$ |
| Harbor Co. | $93.46 | $100 / 93.46 - 1 \approx 7\%$ |

The **credit spread** is the yield on a bond that can default minus the yield on a safe bond with the same maturity (and the same currency). Here it is $7\% - 4\% = 3$ percentage points, or **300 basis points (bp)**.

Harbor's 7% is a **promised** rate. You earn it only if Harbor pays in full.

#### Step 2: Count both outcomes

Picture 100 possible versions of next year. In 98, Harbor pays $100. In 2, it defaults and you get $40.

$$
\text{Average payoff} = 0.98 \times 100 + 0.02 \times 40 = 98.80
$$

Putting the same $93.46 into the government bond gives $93.46 \times 1.04 \approx 97.20$.

```mermaid
flowchart LR
    A["Pay $93.46 today"] --> B{"One year later"}
    B -->|"98 in 100: paid"| C["Receive $100"]
    B -->|"2 in 100: default"| D["Receive $40"]
    C --> E["Average: $98.80"]
    D --> E
    E --> F["Safe choice gives $97.20"]
    F --> G["Harbor averages $1.60 more"]
```

So Harbor covers its average loss and leaves **$1.60 extra on average**.

#### Step 3: Find the point where the two tie

What price would make Harbor only just match the government bond?

$$
\text{Breakeven price} = \frac{98.80}{1.04} = 95.00
$$

At $95.00, Harbor's yield is $100/95 - 1 \approx 5.26\%$. The **breakeven spread** is the spread at which the risky bond's *average* payoff equals the safe bond's payoff. Here it is about **126 bp**.

The market offers 300 bp, which is **174 bp more than breakeven**.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 325" role="img" aria-label="Harbor yield split into safe yield, breakeven spread and premium (svg_diagram)">  
<title>Harbor yield stack (svg_diagram)</title>  
<rect x="40" y="20" width="120" height="70" fill="`#d99a2b`" />  
<rect x="40" y="90" width="120" height="50" fill="`#c96a6a`" />  
<rect x="40" y="140" width="120" height="160" fill="`#6b8fb5`" />  
<g font-family="sans-serif" font-size="14" fill="currentColor">  
<text x="176" y="50">Premium: 174 bp</text>  
<text x="176" y="70">pay beyond the average loss</text>  
<text x="176" y="112">Breakeven spread: 126 bp</text>  
<text x="176" y="132">covers the average loss</text>  
<text x="176" y="224">Safe yield: 4%</text>  
<text x="40" y="320">Harbor yield: 7% (svg_diagram)</text>  
<text x="460" y="76">spread</text>  
<text x="460" y="94">300 bp</text>  
</g>  
<path d="M 438 20 H 450 V 140 H 438" fill="none" stroke="currentColor" />  
</svg>

#### Step 4: The rule behind the example

Let $p$ be PD, $L$ be LGD, $r$ the safe yield and $y$ the risky yield. Here $L$ is the share lost of **everything due at maturity**.

Invest $1 and set the two-outcome average equal to the safe payoff:

$$
\underbrace{(1-p)(1+y)}_{\text{paid in full}} + \underbrace{p(1-L)(1+y)}_{\text{default}} = 1+r
$$

Factor out $(1+y)$:

$$
(1+y)(1-pL) = 1+r
$$

Solve for $y$, then subtract $r$:

$$
\text{breakeven spread} = y - r = \frac{(1+r)\,pL}{1-pL}
$$

Now use the small-change shortcut with $x = pL$. Then $1+y \approx (1+r)(1+pL)$. Expanding gives $1 + r + pL + r \cdot pL$. The last term is small × small, so drop it:

$$
\boxed{\text{breakeven spread} \approx PD \times LGD}
$$

| Case (safe yield 4%) | Shortcut | Exact |
| --- | --- | --- |
| PD 2%, LGD 60% | 120 bp | 126 bp |
| PD 20%, LGD 60% | 1,200 bp | 1,418 bp |

The shortcut is close when $PD \times LGD$ is small. It drifts badly when it is large.

> [!question] Checkpoint 1  
> The safe yield is 5%, PD is 1% and LGD is 50%. Find the breakeven spread both ways.

> [!check]- Answer & Why  
> Shortcut: $0.01 \times 0.50 = 50$ bp. Exact: $1.05 \times 0.005 / 0.995 \approx 52.8$ bp.
>
> The exact figure is a little higher because the survivors' payments must make up both the lost principal and the lost interest. If this is unclear, redo Step 3 with these numbers before going on.

#### Step 5: What the excess pays for

A **premium** here means extra yield paid to you for accepting something unpleasant. (This differs from a bond priced at a "premium" above par.)

**Risk premium: when the loss arrives matters.** Take two bonds, each with PD 2% and LGD 60%. Out of 100 possible years, suppose 10 are hard times, when your own income is down and cash is scarce.

|  | Bond A | Bond B |
| --- | --- | --- |
| Default years in 100 | 2 | 2 |
| When they happen | Ordinary years | Hard years |
| Expected loss | Same | Same |
| How much it hurts you | Less | More |

A hole in your money hurts more when you cannot easily fill it. Buyers therefore pay less for B, so B offers a higher spread. A Wharton finance researcher similarly explains this premium by pointing to corporate bonds suffering defaults during a major economic crisis. [wharton.upenn.edu](https://knowledge.wharton.upenn.edu/?p=42625)

**Liquidity premium: pay for a bond that is hard to sell.** Suppose there is a 25% chance you need cash before maturity. A rarely traded bond would then fetch 2% less than an easily traded one. The average cost is $0.25 \times 2\% = 0.5\%$, or about 50 bp for a one-year holding. You would want extra yield to cover at least that. This is a simplified sketch, not a full pricing model.

A study of 68 firms over 2001–2002 found that most of the spread was tied to default risk, and the remainder was closely linked to how hard individual bonds were to trade. Its "default" portion includes pay for bearing the risk as well as expected loss. [nber](https://www.nber.org/papers/w10418.pdf)

**A limit you must remember:** one price gives one spread. It does not tell you how much is risk premium and how much is liquidity premium. Splitting them needs extra data and assumptions. Errors in your PD or LGD estimate also hide inside the "excess".

> [!question] Checkpoint 2  
> Bonds C and D have the same maturity, PD and LGD. C's spread is 180 bp and D's is 250 bp. Give two explanations that do not require D to be more likely to default.

> [!check]- Answer & Why
>
> - D may be harder to sell, so buyers demand a larger liquidity premium.
> - D's defaults may tend to arrive when money is scarce, so buyers demand a larger risk premium.
>
> Equal PD and LGD give equal breakeven spreads. The 70 bp difference must come from something beyond average loss.

### Worked → Faded Practice + Misconception Repair

#### Worked example: Lantern Co.

The safe yield is 3%. Lantern's one-year promise of $100 costs $92.59. PD is 4% and LGD is 50%.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Find the yield | $100/92.59 - 1 = 8\%$ | A price cannot be compared with a rate, so convert it. |
| 2. Find the spread | $8\% - 3\% = 500$ bp | This removes what the safe bond already pays. |
| 3. Find breakeven | $1.03 \times 0.02 / 0.98 \approx 210$ bp | This is the part needed for average loss. |
| 4. Find the excess | $500 - 210 = 290$ bp | This is pay beyond average loss. |
| 5. Check in dollars | $98 / 1.03 \approx 95.15$ | The market price of $92.59 is below the breakeven price, which agrees with step 4. |

#### Your turn: Quarry Co.

> [!question] Faded Practice  
> The safe yield is 5%. Quarry's one-year promise of $100 costs $90.91. PD is 3% and LGD is 70%.
>
> Step 1 is done: the yield is $100/90.91 - 1 = 10\%$. Complete steps 2 to 5.

> [!check]- Answer & Why  
> 2. Spread: $10\% - 5\% = 500$ bp.  
> 3. Breakeven: $pL = 0.021$, so $1.05 \times 0.021 / 0.979 \approx 225$ bp (shortcut: 210 bp).  
> 4. Excess: $500 - 225 = 275$ bp.  
> 5. Average payoff: $0.97 \times 100 + 0.03 \times 30 = 97.90$. Breakeven price: $97.90/1.05 \approx 93.24$. The market charges $90.91, about $2.33 less.
>
> Quarry and Lantern have the same 500 bp spread but different breakevens. The spread alone did not tell you how risky either one was.

#### Misconception 1: "The spread is the market's probability of default"

Test this on Harbor.

| Reading of the 300 bp | Implied PD | What is wrong |
| --- | --- | --- |
| "Spread = PD" | 3% | It ignores LGD. |
| Spread ÷ LGD (shortcut) | 5% | It assumes there is no premium at all. |
| Exact version of the line above | 4.67% | It makes the same assumption. |
| Your estimate from the start | 2% | It comes from outside the price. |

The 4.67% is a **breakeven PD**: the default rate that would use up the whole spread. It comes from $(100 - 97.20)/60$. It is not automatically a forecast.

History shows why this matters. For corporate bonds from 1866 to 2008, one study found that spreads averaged about twice default losses, leaving a premium of roughly 80 bp. That is a long-run average, not a rule for any one bond. [gsb.stanford.edu](https://www.gsb.stanford.edu/index%2ephp/node/326936)

#### Misconception 2: "No default yet, so the extra yield is free income"

Invest a fresh $1,000 each year. The government bond earns $40. Harbor earns $70 if it pays, which is $30 extra.

If Harbor defaults, you get back 40% of $1,070, or $428. That is **$612 less** than the government bond's $1,040.

Here is one possible run:

| Year | Result | Running total against the safe choice |
| --- | --- | --- |
| 1 to 5 | Paid | +$150 |
| 6 | Default | −$462 |

One default erases more than 20 good years of extra income. It can also arrive in year 1.

At the breakeven yield of 5.26%, the extra would be about $12.63 a year, and 49 good years would exactly pay for 1 default year. So of Harbor's $30, about **$12.63 is cover for loss that has not happened yet**. The other $17.37 is your average reward for bearing risk. Neither part is free.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can a bond with PD 2% and LGD 60% reasonably offer a 300 bp spread instead of about 126 bp?

> [!check]- Answer & Why  
> A complete answer has three links:
>
> - About 126 bp only makes the **average** payoff match the safe bond.
> - A buyer who is only matched on average has no reward for losses that may hit at a bad time.
> - That buyer also has no reward for the chance of having to sell a hard-to-sell bond at a discount.
>
> The other 174 bp can pay for these. The price alone cannot say how much goes to each, and part may reflect a PD or LGD estimate that differs from other buyers' estimates.

> [!question] 2. Apply it to a new case  
> Cedar Bank is funded largely by uninsured deposits that can leave at any time. The safe yield is 2%. A rarely traded one-year bond yields 4.5%. The treasurer estimates PD at 5% and LGD at 60%, and says: "95 times in 100 we earn an extra 2.5 points. It is easy income."
>
> (a) Find the breakeven spread. (b) Judge the treasurer's claim. (c) Name a second danger that comes from the bank's funding.

> [!check]- Answer & Why  
> **(a)** $pL = 0.05 \times 0.60 = 0.03$. Breakeven spread: $1.02 \times 0.03 / 0.97 \approx 315$ bp.
>
> **(b)** The spread is only 250 bp, **below breakeven**. The average return is $1.045 \times 0.97 - 1 \approx 1.37\%$, less than the safe 2%. The bank would usually see a gain and still lose on average, because the rare loss is large. The bond offers no premium on these estimates.
>
> **(c)** If depositors leave, the bank may have to sell this thinly traded bond at a discount before maturity. The discount becomes a real loss that reduces equity, even if the bond never defaults. A shortage of cash can therefore push a weak bank toward insolvency.
>
> **What could change the verdict:** a lower, well-supported PD or LGD. At LGD 60%, the PD that just breaks even here is about 4% (the exact value is $(1 - 1.02/1.045)/0.6 \approx 3.99\%$).

### Retention Anchors

**Core primitives**

- **Credit spread:** risky yield minus safe yield at the same maturity.
- **Breakeven spread:** the spread that only covers average default loss, about PD × LGD.
- **Risk premium:** extra pay for bearing uncertain losses, especially ones that arrive at bad times.
- **Liquidity premium:** extra pay for holding a bond that may be costly to sell.

**Causal edges**

- Higher PD or LGD → higher breakeven spread.
- Loss more likely in hard times, or bond harder to sell → buyers pay less → higher spread.
- Lower price for the same promise → higher yield → wider gap over the safe yield.

**Boundary conditions**

- The formula here is for one year with two outcomes. Longer bonds need a year-by-year cash-flow schedule.
- PD × LGD is a shortcut for small values.
- A spread is observed from a price. PD, LGD and the premium split are estimates.
- A year without default does not show that the extra yield was free.
