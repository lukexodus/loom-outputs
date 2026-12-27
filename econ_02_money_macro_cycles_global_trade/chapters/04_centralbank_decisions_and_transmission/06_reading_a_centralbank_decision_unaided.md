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
