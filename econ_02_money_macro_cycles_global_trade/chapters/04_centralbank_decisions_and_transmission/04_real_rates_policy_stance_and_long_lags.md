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
