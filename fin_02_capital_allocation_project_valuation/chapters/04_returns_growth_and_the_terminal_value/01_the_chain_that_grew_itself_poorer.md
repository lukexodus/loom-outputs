## The Chain That Grew Itself Poorer

### Advance Organizer

You can already turn operating profit into free cash flow and discount it to a net present value (NPV). This unit, the first in Returns, Growth and the Terminal Value, adds a quick test you can run on any growth story:

**Does the money tied up in this business earn more than that money costs?**

The test matters because business cases, acquisition pitches and public infrastructure deals often lead with growth: more stores, more customers, more traffic. Rising sales show that a business is getting bigger. They do not show that its owners are getting richer.

> [!question] Entry Prediction  
> A retailer opens one new store at the start of each year for five years. Each store:
>
> - ties up $1,000k of cash,
> - earns $70k a year in profit after tax,
> - lasts five years, then hands the full $1,000k back.
>
> Investors could earn **10% a year** elsewhere at the same risk. Revenue and profit rise every year. Is the expansion plan worth more than zero, exactly zero, or less than zero today? Commit to an answer before reading on.

> [!check]- Answer & Why  
> **Less than zero: about −$474k in today's money.** Each $1,000k could earn $100k a year elsewhere, but the store earns only $70k. Every new store adds profit and also adds a bigger bill for the money used. The bill grows faster than the profit.

### Intuition to Formalism (Concreteness Fading)

*All amounts below are in $ thousands.*

#### Concrete: one store

Each year the store sells 2,000. Its operating costs, including depreciation, are 1,900. That leaves an operating profit of 100. After 30% tax, the after-tax operating profit (**NOPAT**) is 70.

The 1,000 pays for shop fittings, equipment and the stock on the shelves. This is the store's **invested capital**: the money tied up so that the business can operate.

To keep the arithmetic clean, assume that:

- each year's equipment spending equals depreciation, so invested capital stays at 1,000,
- stock levels do not change, so free cash flow equals NOPAT,
- the full 1,000 is recovered at the end of year 5, with no tax on disposal. This is generous to the store.

| Year | Cash flow | Discount factor at 10% | Present value |
| --- | --- | --- | --- |
| 0 | −1,000 | 1.0000 | −1,000.00 |
| 1 | 70 | 0.9091 | 63.64 |
| 2 | 70 | 0.8264 | 57.85 |
| 3 | 70 | 0.7513 | 52.59 |
| 4 | 70 | 0.6830 | 47.81 |
| 5 | 70 + 1,000 | 0.6209 | 664.39 |
| **NPV** |  |  | **−113.72** |

*(Present values use unrounded factors.)*

The store makes a profit every single year, yet it is worth about 886 and costs 1,000.

#### Representational: the chain

| Year | Stores open | Revenue | NOPAT | Invested capital | NOPAT ÷ capital | NOPAT minus 10% of capital |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2,000 | 70 | 1,000 | 7% | −30 |
| 2 | 2 | 4,000 | 140 | 2,000 | 7% | −60 |
| 3 | 3 | 6,000 | 210 | 3,000 | 7% | −90 |
| 4 | 4 | 8,000 | 280 | 4,000 | 7% | −120 |
| 5 | 5 | 10,000 | 350 | 5,000 | 7% | −150 |

Revenue and NOPAT grow fivefold. The yearly shortfall also grows fivefold.

Each store is worth −113.72 **on the day it opens**. Stores that open later must be discounted back to today:

$$
-113.72 \times (1 + 0.9091 + 0.8264 + 0.7513 + 0.6830) \approx -474
$$

```mermaid
flowchart LR
    A["Open one more store"] --> B["Tie up 1,000 more"]
    A --> C["Sell 2,000 more a year"]
    C --> D["Earn 70 more NOPAT a year"]
    B --> E["That money needs 100 a year"]
    D --> H["Reported profit rises"]
    D --> F["Yearly gap: 70 - 100 = -30"]
    E --> F
    F --> G["Store NPV: about -114"]
```

#### Abstract: the rule

**Return on invested capital (ROIC)** is the profit earned per dollar tied up:

$$
\text{ROIC} = \frac{\text{NOPAT}}{\text{Invested capital}}
$$

This unit divides each year's NOPAT by the capital in place at the start of that year.

The **spread** is the gap between ROIC and the required return $r$, which is your opportunity cost:

$$
\text{Spread} = \text{ROIC} - r
$$

For the store, ROIC is 7%, $r$ is 10%, and the spread is −3%.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 260" width="100%" style="max-width:520px" role="img" aria-label="Three stores compared with a 10 percent required return (svg_diagram)">  
<title>Spread between ROIC and required return (svg_diagram)</title>  
<rect x="60" y="126" width="80" height="84" fill="`#c0392b`" />  
<rect x="200" y="90" width="80" height="120" fill="`#7f8c8d`" />  
<rect x="340" y="42" width="80" height="168" fill="`#2e8b57`" />  
<line x1="30" y1="210" x2="450" y2="210" stroke="currentColor" stroke-width="1.5" />  
<line x1="30" y1="90" x2="450" y2="90" stroke="currentColor" stroke-width="2" stroke-dasharray="7 5" />  
<g fill="currentColor" font-family="sans-serif" font-size="13" text-anchor="middle">  
<text x="72" y="81">Required 10%</text>  
<text x="100" y="118">ROIC 7%</text>  
<text x="240" y="81">ROIC 10%</text>  
<text x="380" y="34">ROIC 14%</text>  
<text x="100" y="230">NPV −114</text>  
<text x="240" y="230">NPV 0</text>  
<text x="380" y="230">NPV +152</text>  
<text x="100" y="249">destroys value</text>  
<text x="240" y="249">breaks even</text>  
<text x="380" y="249">creates value</text>  
</g>  
</svg>

*Three versions of the store, each tying up 1,000 for five years. The dashed line is the bar to clear.*

#### Why the spread controls NPV

Picture a project that pays exactly 10% of its capital each year (100) and then returns the 1,000. It is like a deposit at the going rate, so it is worth exactly 1,000 and its NPV is zero.

Our store pays 30 less than that each year. Those missing payments are its entire NPV:

$$
\text{NPV} = \text{Spread} \times \text{Invested capital} \times (d_1 + d_2 + \dots + d_n)
$$

Here $d_t = 1/(1+r)^t$ is the discount factor for year $t$. For the store:

$$
-0.03 \times 1{,}000 \times 3.7908 = -113.72
$$

This shortcut needs **all** of these: the same capital, ROIC and required return every year, and the capital recovered in full at the end. Otherwise, discount the cash flows year by year.

#### Your turn: a faded example

A kiosk ties up 500. Each year it sells 800, with operating costs (including depreciation) of 740. Tax is 25%, the required return is 12%, and it runs for four years. The shortcut's conditions hold.

> [!question] Step 1: find NOPAT and ROIC

> [!check]- Answer & Why  
> Operating profit is 800 − 740 = 60. NOPAT is 60 × 0.75 = **45**. ROIC is 45 ÷ 500 = **9%**. Use profit after tax, because tax is money the owners never receive.

> [!question] Step 2: find the spread, in percent and in money per year

> [!check]- Answer & Why  
> The spread is 9% − 12% = **−3%**, or −0.03 × 500 = **−15 a year**. The kiosk needs 60 of NOPAT to cover its money's cost and earns only 45.

> [!question] Step 3: find the NPV. The discount factors are 0.8929, 0.7972, 0.7118 and 0.6355.

> [!check]- Answer & Why  
> The factors add to 3.0373, so NPV = −15 × 3.0373 ≈ **−45.6**. The shortfall arrives over time, so each year's −15 counts for less than 15 today.

### First-Principles Mechanism & Misconceptions

#### The causal chain

Money used in one place cannot earn its return somewhere else. Accounting profit subtracts wages, rent and depreciation, but it does not subtract the **return the investors gave up**. So a business can report a profit while leaving its investors worse off than their alternative.

Growth repeats the underlying deal at a larger size. If the deal has a positive spread, repeating it adds value. If the spread is negative, repeating it adds losses in value.

#### Misconception: growth in revenue and profit always creates value

> [!question] Predict  
> The chief executive says, "Profit will rise from 70 to 350. Open the stores faster." If all five stores opened today instead of one a year, what would happen to value?

> [!check]- Answer & Why  
> **It would get worse:** 5 × −113.72 ≈ **−569**, compared with −474.
>
> **Refute:** Profit rose because more money went in. Even a bank deposit produces more interest when you add more to it.
>
> **Repair:** Ask two questions together. How much more profit is there, and how much more capital did it take? Then compare that return with $r$. Here, faster growth only brings the value loss forward.

#### Trap: "We borrow at 6%, so 7% is good enough"

The bar is set by the risk of the **use** of the money, not by the interest rate on one source of it. A lender may accept 6% because debt is a fixed promised claim that is paid first. The owners take what is left, carry more of the risk and require more. Here the 10% already describes what investors need for this store. A cheap loan does not turn a 7% store into a good one.

#### Trap: "The model says exactly −113.72"

The two decimals show careful arithmetic, not a reliable forecast. The store breaks even when NOPAT is 100. That needs an operating profit of 100 ÷ 0.70 = 142.86, or a margin of about **7.1%** instead of 5%. The margin is the load-bearing assumption, so test it against comparable stores.

#### Boundary conditions

- **A weak first year is not a verdict.** A new store may need time to build sales. Judge the NPV over its whole life.
- **Old assets can flatter ROIC.** If equipment is run down and not replaced, invested capital shrinks on paper and the ratio can rise without the business improving.
- **Owned resources still count.** A store on company land uses capital, because the land could be sold or rented out.
- **Compare like with like.** Set a nominal ROIC (including inflation) against a nominal required return.

### Contrasting Cases

#### Case 1: same margin, different capital

|  | Heavy store | Lean store |
| --- | --- | --- |
| Revenue | 2,000 | 2,000 |
| NOPAT | 70 | 70 |
| Invested capital | 1,000 | 500 |
| ROIC | 7% | 14% |
| Spread at $r$ = 10% | −3% | +4% |
| Five-year NPV | −114 | +76 |

**Non-example of ROIC:** profit margin (profit ÷ sales). Both stores have the same margin, but only one covers the cost of its capital. Margin does not tell you how much money was needed to produce the sales.

#### Case 2: the good company bought badly

A target business has 1,250 of invested capital and earns 200 of NOPAT, an ROIC of **16%**. A buyer pays 2,500 for it, so the buyer's return on the money paid is 200 ÷ 2,500 = **8%**.

At $r$ = 10%, the buyer is short 50 a year. Assume level profit for five years, no synergies and resale at the full 2,500. The NPV is then about **−190**.

This is Wreck 2 again. The business's ROIC describes its operations. The buyer's money includes the acquisition premium, and that money also has to earn its keep.

#### Case 3: the toll road concession

Under a concession contract, a private operator invests 5,000 (now in $ millions) to build and run a road. The required return is 11%, and tax is 25%.

|  | Forecast traffic | Traffic 20% lower |
| --- | --- | --- |
| Revenue | 1,500 | 1,200 |
| Operating costs, mostly fixed | 700 | 700 |
| NOPAT | 600 | 375 |
| ROIC | 12% | 7.5% |
| Spread | +1% | −3.5% |

A thin positive spread turns sharply negative because revenue falls while costs stay put.

"It is a public-private partnership, so the government carries none of this" is unsafe. If the contract guarantees revenue, or the government rescues a road it cannot allow to close, some of the shortfall returns to the public. To find out how much, read the guarantees, termination payments and renegotiation terms.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, explain how a business can raise its profit every year and still destroy value.

> [!check]- Answer & Why  
> Each expansion ties up more capital. If that capital earns less than the required return, the extra profit is smaller than what investors gave up to produce it. Total profit rises, while each addition has a negative NPV. A complete answer names **capital**, **required return** and the **negative spread**.

> [!question] 2. Discrimination  
> Which of these adds value? Assume the shortcut's conditions hold.
>
| Project | NOPAT | Invested capital | Required return |
| --- | --- | --- | --- |
| X | 300 | 3,000 | 8% |
| Y | 900 | 10,000 | 12% |
| Z | 50 | 250 | 15% |

> [!check]- Answer & Why
>
| Project | ROIC | Spread | Yearly value gap |
| --- | --- | --- | --- |
| X | 10% | +2% | +60 |
| Y | 9% | −3% | −300 |
| Z | 20% | +5% | +12.5 |
>
> **X and Z add value.** Y has the largest profit and destroys value. Z has the widest spread, but X adds more money because its spread applies to much more capital (assuming the same project life and discounting each at its own rate, X's NPV is still larger).

> [!question] 3. Novel transfer  
> A water-treatment partnership ties up 400 ($ millions). The required return is 11%. The forecast NOPAT was 52 a year, but the actual figure is 34. The government has promised to top up the operator's after-tax profit to at least 40.
>
> Find the forecast spread, the actual spread after the top-up, and who bears the shortfall against the required return.

> [!check]- Answer & Why
>
> - **Forecast:** ROIC is 52 ÷ 400 = 13%, so the spread is **+2%**.
> - **Required NOPAT:** 11% × 400 = 44.
> - **After the top-up:** the operator receives 40, an ROIC of 10% and a spread of **−1%**.
> - **Who bears it:** the project itself is short 10 a year (44 − 34). The government pays 6 and the operator is short 4.
>
> The guarantee **moves** part of the shortfall to the public. It does not make the project earn any more.

> [!question] 4. Spiral link: A Dollar Later Is Worth Less  
> The store falls short by 30 a year for five years. Why is its NPV −113.72 and not −150?

> [!check]- Answer & Why  
> The shortfalls happen at different dates. A dollar missed in year 5 costs less today than a dollar missed in year 1, because a smaller sum invested today at 10% would grow to replace it. Discounting each −30 and adding the results gives −113.72. Adding 150 treats all five dates as if they were today.

### Retention Anchors

**Primitives**

- **Invested capital:** money tied up so the business can operate.
- **ROIC:** NOPAT ÷ invested capital.
- **Spread:** ROIC − required return.

**Causal edges**

- Positive spread → the capital is worth more than it costs.
- Zero spread → it is worth what it costs.
- Negative spread → it is worth less than it costs, even while profitable.
- More of a negative-spread deal → more profit **and** more value lost.

**Refuted misconceptions**

- "Rising profit means rising value." Check the capital needed to get it.
- "A healthy margin means a healthy return." Margin ignores capital.
- "Beating the loan rate is enough." The bar reflects the risk of the use.
- "A precise NPV is an accurate NPV." Find the load-bearing assumption.
- "A partnership removes public risk." Read what the government has promised and what it could not let fail.
