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
