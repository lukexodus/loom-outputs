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
