## Hedge or Hidden Bet?

### Advance Organizer

**Where you are:** Chapter 6, *Hedging: Moving Risk, Not Deleting It*. You can already size a hedge and name what it leaves behind.

**Two refreshers:**

- **The deleveraging spiral:** losses raise leverage, which forces sales that push prices down and cause more losses.
- **What every hedge leaves behind:** a hedge can remove one risk while keeping or adding basis risk, counterparty risk, collateral-cash risk or tenor mismatch.

**The problem solved here:** someone shows you a program labeled "hedge". Does it protect them, or is it a bet or a cash trap? You will decide by building a table of **net value** and **cash need** across several futures.

> [!question] Entry Prediction  
> A pension scheme buys government bonds that gain and lose value pound-for-pound with the pensions it owes. It pays for part of those bonds with borrowed money. Long-term interest rates suddenly jump.
>
> Which is most likely, and why?  
> **A.** The two sides cancel, so nothing important happens.  
> **B.** The two sides cancel in value, yet the scheme may be forced to sell.  
> **C.** The pensions owed become more expensive, so the scheme is immediately poorer.

> [!check]- Answer & Why  
> **B.** Higher rates lower the present value of both the pensions owed and the bonds, so net value barely changes. But the lender cares about the bonds, which have fallen, and asks for cash **now**. A smaller pension debt is a real gain, but it is not cash you can hand to a lender.
>
> A looks only at value. C gets the direction backward: higher rates make a future payment worth *less* today.

---

### Concrete-to-Abstract Model

#### The grounded case

In late September 2022, long-term UK government bond yields jumped by more than a percentage point within days. (UK government bonds are called **gilts**.) Many pension schemes had hedged with borrowed money. They received urgent demands for cash and sold gilts to meet them. The Bank of England began temporary gilt purchases on 28 September to interrupt the spiral.

Here is a **stylized** version with invented round numbers. A **pension scheme** is a pot of assets set aside to pay retirees.

| The scheme owns | Value | The scheme owes | Value |
| --- | --- | --- | --- |
| Stake in a bond fund | £40m | Pensions (present value) | £100m |
| Cash buffer | £8m |  |  |
| Shares and property (weeks to sell) | £52m |  |  |

The pensions have a modified duration of 20, so their value moves about £20m for each 1 percentage point change in rates.

To match that, the scheme needs £100m of bonds with the same duration. It has only £40m to spare. So the bond fund takes the £40m, **borrows £60m** through repo, and buys £100m of gilts. Leverage is 100 ÷ 40 = **2.5×**.

This is **leveraged hedging**: getting a hedge larger than the money you put into it, using borrowing or derivatives. The value protection is full size, but the cushion against cash demands is much smaller.

#### One shock, two channels

```mermaid
flowchart TD
    R["Long-term rates jump"] --> D["Pension debt falls in value"]
    R --> B["Hedge bonds fall in value"]
    D --> N["Net value about unchanged"]
    B --> N
    B --> C["Cash demanded now"]
    C --> Q{"Buffer covers it?"}
    Q -->|Yes| K["Hedge stays in place"]
    Q -->|No| S["Forced sale of bonds"]
    S --> U["Hedge now smaller than the debt"]
    S --> P["Price impact pushes yields higher"]
    P --> B
```

The upper path is the **value channel**, where the hedge works. The lower path is the **cash channel**, where it can break. The loop back to the bonds is contagion: one fund's sales lower the prices that every other holder depends on.

#### The invariant

A **scenario test of hedge effectiveness** asks two questions in *every* scenario, including those where rates move the "wrong" way:

1. **Value:** is the net change acceptably small compared with having no hedge?
2. **Cash:** can every payment be met when it falls due, without a forced sale?

$$
\text{net change} = \text{effect of exposure} + \text{effect of hedge}
$$

$$
\text{cash gap} = \text{cash due} - \text{cash available in time}
$$

A positive cash gap means something has to be sold.

The size of the hedge is measured by the hedge ratio:

$$
h = \frac{\text{DV01 of hedge}}{\text{DV01 of exposure}}
$$

**Over-hedging** means $h > 1$: the hedge is more sensitive than the thing it protects. The extra part offsets nothing, so it is a bet.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: test the pension hedge

**Given:** the bond fund requires its own equity to be at least 40% of the bonds it holds (leverage no higher than 2.5×). This works like a repo haircut. The scheme has £8m available in time. Shares and property are assumed not to move, to isolate the rate effect. All price changes are first-order estimates.

**Step 1: choose scenarios in both directions.** Use −1.0, 0, +0.5 and +1.5 points. Testing only the move you fear hides what the hedge costs in the other direction.

**Step 2: find each side's effect.** Each moves £20m per point. A shrinking debt helps the scheme (+); falling bonds hurt it (−).

**Step 3: find the cash due.** At +1.5 points, the bonds fall from 100 to 70. The loan is still 60, so fund equity is 10. The rule demands 40% × 70 = 28. Cash due is 28 − 10 = **18**.

| Rate move | Debt effect | Bond effect | Net, hedged | Net, unhedged | Cash due | Cash gap |
| --- | --- | --- | --- | --- | --- | --- |
| −1.0 | −20 | +20 | 0 | −20 | 0 | none |
| 0 | 0 | 0 | 0 | 0 | 0 | none |
| +0.5 | +10 | −10 | 0 | +10 | 6 | none |
| +1.5 | +30 | −30 | 0 | +30 | 18 | **10** |

*(All money in £m.)*

**Step 4: judge value.** The net change is zero in every row. As a value hedge, it works.

**Step 5: judge cash.** It survives +0.5 but fails at +1.5.

**Step 6: follow the failure.** The scheme delivers its £8m, lifting fund equity to 18. At 40%, that equity supports only 18 ÷ 0.4 = 45 of bonds. The fund holds 70, so it must sell **25**.

**Step 7: follow the path.** Suppose rates then fall all the way back. The pension debt climbs back by 30. The fund now holds only 45 of its former 70 bonds, so it recovers about 30 × 45/70 ≈ 19.3. The net loss is about **£10.7m**, even though rates ended where they started.

**Verdict:** a sound value hedge with a fragile cash design. Lower leverage or a larger buffer would fix it, at the price of tying up more money in low-risk assets.

#### Faded practice: the shrinking borrowing plan

> [!question] Complete the table  
> A company plans to borrow £200m at a fixed rate in six months. It fears rates will rise, so it enters a hedge that gains £16m per 1-point rise and loses £16m per 1-point fall. The planned borrowing has the matching sensitivity: £16m per point.
>
> Then the company **halves** the plan to £100m and leaves the hedge unchanged. The hedge is margined daily.
>
| Rate move | Borrowing effect | Hedge effect | Net | Cash due on hedge |
| --- | --- | --- | --- | --- |
| +1 point | −8 | +16 | +8 | 0 |
| 0 | 0 | 0 | 0 | 0 |
| −1 point | ? | ? | ? | ? |
>
> Fill the last row. Then give $h$ and say what the company now holds.

> [!check]- Answer & Why
>
| Rate move | Borrowing effect | Hedge effect | Net | Cash due on hedge |
| --- | --- | --- | --- | --- |
| −1 point | +8 | −16 | **−8** | **16** |
>
> $h = 16 / 8 = 2$. The company is over-hedged.
>
> Half the hedge still offsets the borrowing. The other half is a **bet that rates will rise**. With no hedge, the swing was ±8; now it is ±8 in the opposite direction, so risk has not shrunk at all. There is also a new demand for £16m of cash, while the £8m benefit of cheaper borrowing arrives gradually through lower interest bills.
>
> **Fix:** cut the hedge in half when the plan is cut in half. A hedge must be resized when the exposure changes.

#### Misconception repair

**"It is labeled a hedge, so it reduces risk."** When hedge and exposure follow the same rate, the remaining swing is $|1-h|$ times the unhedged swing. At $h = 1$ it is zero. At $h = 2$ it equals having no hedge. Above 2, the "hedge" is riskier than doing nothing.

**"If it works at maturity, the path does not matter."** It matters if you cannot stay in the trade until maturity. The pension example lost £10.7m on a round trip because the sold bonds could not recover for their former owner.

**"Running short of cash is one problem; insolvency is another."** In a panic they can be one event seen at two moments. A cash call forces sales, price impact deepens losses, and losses consume equity. In the example, a 2-point rise would wipe out the bond fund's entire £40m equity, even while the scheme's pension debt was falling.

**"AAA-rated holdings mean little tail risk."** A rating is an opinion about credit loss, not a ceiling on price falls. A 30-year zero-coupon bond loses about 25% when its yield goes from 4% to 5%, however highly it is rated. A AAA slice of a securitized pool can also suffer cliff losses if defaults cluster more than assumed.

---

### Exit Check (Production & Transfer)

> [!question] Explain the cause  
> Two positions cancel each other in value. In four or five sentences, explain how their owner can still end up with a permanent loss.

> [!check]- Answer & Why  
> The losing side can demand cash immediately, while the gaining side may produce no usable cash until later. If the buffer is too small, the owner must sell or close part of the hedge. That sale locks in the loss on the closed part. It also leaves less hedge to recover if the market reverses, and it exposes the owner if the market moves again. If many holders sell at once, price impact makes the next cash demand larger.
>
> A complete answer links **timing → shortfall → forced sale → lost protection**. Saying only "hedges have costs" misses the mechanism.

> [!question] Apply it to a new case  
> A fund holds £100m of corporate bonds. Both their rate duration and spread duration are 6. To "be extra safe", the manager sells government bond futures with **1.5 times** the portfolio's rate DV01. The fund has £5m of cash available for margin.
>
> Test two scenarios using first-order estimates:
>
> - **S1:** government yields rise 1 point; spreads are unchanged.
> - **S2:** government yields fall 1 point; spreads widen 2 points.
>
> Tabulate hedged net value, unhedged net value and cash gap. Judge the program, then name one contagion path.

> [!check]- Answer & Why  
> The bonds move £6m per point of rate or spread. The futures move £9m per point of government yield.
>
| Scenario | Bond effect | Futures effect | Net, hedged | Net, unhedged | Cash due | Cash gap |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | −6 | +9 | +3 | −6 | 0 | none |
| S2 | +6 − 12 = −6 | −9 | **−15** | −6 | 9 | **4** |
>
> **Judgment:** this is over-hedged on rates ($h = 1.5$) and unhedged on spreads. The government futures do nothing about the £12m spread loss. In S2 the program loses 2.5 times as much as no hedge and also runs out of cash.
>
> **Would $h = 1$ solve it?** No. S1 would net to zero, but S2 would still lose £12m, with £6m due against £5m of cash. Without the futures, the bonds' rate gain would have cushioned part of the spread loss. A matched rate hedge can be correct for rate risk and still make this particular scenario worse.
>
> **Contagion path:** the cash gap forces corporate bond sales → price impact widens spreads → other holders of similar bonds lose value → leveraged holders face their own cash demands and sell.

---

### Retention Anchors

**Core primitives**

- **Scenario test:** tabulate net value *and* cash need, in both directions and in combined shocks.
- **Over-hedging:** $h > 1$; the excess is a bet.
- **Leveraged hedging:** full-size value protection resting on a smaller cash cushion.

**Causal edges**

- Rate or spread move → hedge loss → cash call.
- Cash call above buffer → forced sale → smaller hedge and locked-in loss.
- Many forced sales → price impact → larger calls elsewhere.
- Exposure shrinks while the hedge stays fixed → $h$ rises.

**Boundary conditions**

- The $|1-h|$ shortcut assumes hedge and exposure follow the same rate. Otherwise, add basis risk as its own scenario.
- Duration estimates grow less accurate for large moves; add the convexity correction when size matters.
- A matched total DV01 can still fail when the yield curve steepens or flattens; check by maturity bucket.
- Passing a test covers only the scenarios and deadlines you put in it.
